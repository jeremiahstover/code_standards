# musl standards

| | |
|---|---|
| Codebase | musl libc ([source](https://musl.libc.org/)) |
| Version | 1.2.6 |
| Commit | none: release tarball without git history |
| Extracted | 2026-12-19 |
| Areas | A internals and startup: `src/internal`, `src/include`, `ldso`, `crt`, `src/env`, `src/exit`, `src/errno`, `src/conf`, top-level `arch/*` headers · B threads and signals: `src/thread`, `signal`, `process`, `sched`, `aio`, `setjmp` · C stdio and strings: `src/stdio`, `string`, `stdlib`, `multibyte`, `ctype` · D malloc and syscall wrappers: `src/malloc`, `unistd`, `stat`, `mman`, `fcntl`, `dirent`, `select`, `termios`, `temp`, `ipc`, `mq`, `legacy`, `misc`, `linux` · E maths: `src/math`, `fenv`, `complex` · F locale and time: `src/locale`, `time`, `passwd`, `search`, `prng` · G regex, network, crypt: `src/regex`, `network`, `crypt` · H headers and build: `include`, `arch/*/bits`, `Makefile`, `configure`, `tools` |
| Sampled | E: 68 of 232 generic and 19 of 257 per-arch maths files, and 20 of 68 complex files, read in full. D: about half of `src/misc` and two thirds of `src/malloc/oldmalloc`. F: generated character-set tables read only at their heads. G: `regcomp.c` and the DES/MD5/SHA-256 crypt files read in part. H: key headers read in full, the rest of `include/` by search. Every claim about "all" or "every" file rests on a search across the whole folder. |
| Rules | 148 (core: 67, local: 81) |

Extracted by the procedure in [method/extraction.md](../../method/extraction.md), in the format
of [method/rule-schema.md](../../method/rule-schema.md). Every `file:line` reference is relative to
the musl source root, and each was opened in the source and confirmed while the set was merged.
A rule is core when its checked evidence spans at least three of the eight areas above.

## Character of the codebase

musl is a C standard library for Linux that aims to be small, correct and safe to link statically.
Most of the rules follow from that aim.

- **Small, independent pieces.** Nearly every public function sits in its own file. Optional
  subsystems are reached through weak aliases to no-op stubs, so a static binary carries only what
  it uses.
- **Strict namespace control.** Implementation names carry a `__` prefix and are `hidden`, public
  names are weak aliases, and lower-level standards never reference higher-level names.
  Allocations internal to the library go through a hidden allocator, so an application can replace
  `malloc` safely.
- **One way to do each thing.** Families are one worker with one-line wrappers. Legacy and
  compatibility names are aliases rather than copies. Kernel results travel as raw negative errno
  and are converted once, at the public boundary.
- **Portability by property, never by name.** Generic code never tests an architecture. It
  selects on type widths and limit macros, and an architecture overrides a generic file by
  supplying one of the same name. Newer kernel interfaces are tried first, with a fallback only
  when the kernel says it doesn't support them.
- **Robust under threads, signals and fork.** No locking while single-threaded. Cancellation is
  turned off around spans that hold resources. Internal signals are hidden. Every lock is taken
  before fork and reset in the child.
- **Distrust of input, few checks elsewhere.** Data from the kernel, other processes and the
  network is bounds-checked at every read. Overflow is ruled out before the arithmetic. Internally
  there is no `assert`: invariants are comments, and an impossible state crashes at once.
- **Spare commenting.** Comments explain only why: hazards, standards gaps and kernel bugs. Thin
  wrappers carry none.

## Using this set in an audit

- **Core** rules hold across musl and reflect its general convictions. **Local** rules belong to
  one area (threads, maths, the headers, the build). They are just as deliberate, but apply only
  where the target has a matching part.
- Read **Applies when** and **Don't apply when** before recommending a rule. Many rules exist
  because musl is a system library that must stay namespace-clean, support static linking, and run
  under signals, threads and fork. A target without those constraints may need the idea behind a
  rule rather than its mechanics.
- **Transfer** marks which rules carry over to non-C targets: `any language` ideas apply to PHP or
  Python code, `C-family` to systems languages, and `C-specific` only to C.
- Exceptions musl itself makes are recorded inside each rule, under Check or Evidence. A target is
  not held to a stricter standard than musl keeps.

## Rule index

**MOD: Module structure**

| ID | Rule | Strength |
|---|---|---|
| MUSL-MOD-001 | Put each public function in its own source file named after it, together only with its own aliases and its trivial variants (`_l`, `_unlocked`); give each float, double and long double variant and each internal kernel a file of its own. | core |
| MUSL-MOD-002 | Make optional subsystems link-time optional: call them through a hook that the caller binds with `weak_alias` to a local no-op (or zero datum), and let the subsystem's own file supply the strong definition. | core |
| MUSL-MOD-003 | Declare internals shared within one area in a private header in that area's folder, and internals shared across areas in `src/internal`; mark every such declaration `hidden` and never put one in a public header. | core |
| MUSL-MOD-004 | Shadow a public header with a private header of the same name under `src/include` that includes the public one by relative path and adds only hidden internal declarations. | core |
| MUSL-MOD-005 | Let an architecture replace a generic source by a file of the same base name in a per-arch sub-folder, picked by the build's wildcard rules; when the override depends on an optional ISA feature, put the fast code under the feature macro and `#include "../<name>.c"` in the `#else`. | core |
| MUSL-MOD-006 | Put each architecture's header differences in a `bits/` fragment under `arch/<arch>/bits/` with an `arch/generic/bits/` fallback, choose between them only by include-path order, and write fragments with no include guard of their own. | local |
| MUSL-MOD-007 | Define every shared public type once in a template (`alltypes.h.in`) expressed in three per-arch width macros, generate the per-arch header with one small sed rule, and let each public header request only the types it needs. | local |
| MUSL-MOD-008 | Duplicate a tiny stateless helper (a one-line macro or a few-line static function) in each file that needs it rather than sharing it through a header. | core |
| MUSL-MOD-009 | Adapt a self-contained subsystem or imported code to the library through one glue header of renaming macros, typedefs and inline wrappers, so the core files keep their own short or upstream names. | local |
| MUSL-MOD-010 | Feed string, wide-string and fd sources to the stream engine by building a `FILE` on the stack with custom read or write hooks, so printf, scanf and the strto* parsers each exist once. | local |
| MUSL-MOD-011 | Isolate code that runs before its own environment exists (before relocation, before the thread pointer) in explicit stages that use only static functions and inline syscalls, and enter each next stage through a barrier the compiler cannot see through. | local |
| MUSL-MOD-012 | Guard every public header with `#ifndef _PATH_H` derived from its path, never `#pragma once`; keep a commonly misnamed header only as a two-line redirect that emits `#warning` and includes the right one. | local |
| MUSL-MOD-013 | Build the whole library as one archive and ship the traditional extra libraries (`libm`, `libpthread`, `librt` and others) as empty archives so existing link lines still work. | local |

**NAM: Naming**

| ID | Rule | Strength |
|---|---|---|
| MUSL-NAM-001 | Give implementation and internal names a `__` prefix (plus a subsystem stem for shared internals) and mark them `hidden`; define a public function under its `__` name and export the public name with `weak_alias`, so library code never references a name from a higher namespace; leave file-static helpers unprefixed. | core |
| MUSL-NAM-002 | Provide variant, legacy and ABI-compatibility names (`_unlocked`, `_l`, `__isoc99_*`, `_IO_*`, `__xpg_*`, `__*_internal`, `drem`, `pow10`, `*64`) as `weak_alias` lines next to the one implementation, or as header macros, never as second copies or forwarding functions. | core |
| MUSL-NAM-003 | State a variant's contract with a fixed suffix: `_cp` for a cancellation point, `_unlocked` for a worker that expects the lock held, `_l` for an explicit locale, `_r` for a caller-supplied buffer, `_a` for an internal worker that grows a caller-owned buffer, and `f`/`l`/`df` for the floating type. | core |
| MUSL-NAM-004 | Name the cross-area private header that holds a subsystem's internal structures `<subsystem>_impl.h`, and each per-architecture hook header that a generic internal header includes `<topic>_arch.h`. | local |
| MUSL-NAM-005 | In public headers, spell every identifier the standard does not name in the reserved namespace: `__x` for struct members, helper macros, inline-function parameters and internal types; omit parameter names from prototypes. | local |

**API: Interface design**

| ID | Rule | Strength |
|---|---|---|
| MUSL-API-001 | Build each function family from one worker and make every derived, legacy or untimed sibling a one-line call to the most general member that only adapts arguments. | core |
| MUSL-API-002 | Make the reentrant `_r` function the real implementation and the non-reentrant interface a call to it that passes function-local static storage. | core |
| MUSL-API-003 | Report a too-small caller buffer as an error (`ERANGE`, `ENOSPC`, `EAI_OVERFLOW`), never as success with a truncated result, and where the result is built in private storage first, test the full length before the first byte reaches the caller's buffer. | core |
| MUSL-API-004 | When the kernel call already matches the POSIX contract, write the wrapper as one line, `return syscall(SYS_x, ...);`, and use raw `__syscall` with no errno conversion for calls that cannot fail. | core |
| MUSL-API-005 | Keep every interface the standard names, and make unsupported options return a fixed error and obsolete database interfaces stubs that return "nothing found", rather than omitting the symbol. | core |
| MUSL-API-006 | Design synchronisation and attribute objects so all-zero is the valid default, with attribute choices packed as bits of one int that `init` copies straight into the object. | local |
| MUSL-API-007 | Model a stream as a struct carrying its own `read`/`write`/`seek`/`close` function pointers, and make `write(f, 0, 0)` the flush operation of every backend. | local |
| MUSL-API-008 | Validate the whole request in a dry run with a null sink before producing any side effect. | local |
| MUSL-API-009 | In a variadic interface, read an optional argument with `va_arg` only when the flags or command say it was passed. | local |
| MUSL-API-010 | Validate arguments to an architecture-dependent operation once in portable C, then call a hidden per-arch primitive that trusts its input. | core |
| MUSL-API-011 | Have argument-reduction kernels return the quadrant as an int and the reduced value as a head+tail pair through an out-array, and state the precondition the caller must meet. | local |
| MUSL-API-012 | Give each `_l` function a real `locale_t` parameter and make one of the pair a one-line call to the other; where the body reads locale data, the plain function passes the thread's current locale to the `_l` worker. | local |
| MUSL-API-013 | Encode small handle state directly in the opaque handle value, with a tag bit, and allocate only for the cases that need mutable state. | local |
| MUSL-API-014 | Pass throwaway out-parameters and small argument arrays as compound literals instead of named locals. | core |
| MUSL-API-015 | Have internal lookup routines fill a caller-supplied array of fixed, named size and return either the number of results or a negative public error code. | local |
| MUSL-API-016 | Leave parameter names out of every prototype in a public header; inline bodies there use reserved `__` names. | local |
| MUSL-API-017 | Expose per-thread or runtime-varying values (`errno`, `MB_CUR_MAX`, `SIGRTMIN`, `h_errno`) as a macro over an accessor function, never as an exported variable. | local |
| MUSL-API-018 | When a type's ABI must change, redirect the public name in the header to a new symbol with an asm label behind one per-arch switch, and keep the old symbol for old binaries. | local |
| MUSL-API-019 | Declare every internal function and object `hidden` so it binds at link time, and leave dynamically exported only the public API plus the data objects the standards force to be interposable. | core |

**ERR: Error handling**

| ID | Rule | Strength |
|---|---|---|
| MUSL-ERR-001 | Inside the library, carry kernel results as raw negative errno values (`__syscall`) and convert them to `-1`/errno exactly once, at the public return, through `__syscall_ret`; report user-space precondition failures the same way, as `return __syscall_ret(-EXXX);`. | core |
| MUSL-ERR-002 | Follow each API family's specified error convention exactly, and translate every lower-level error into that interface's documented error set at the boundary. | core |
| MUSL-ERR-003 | Save errno before internal work and restore it whenever the operation must not visibly change it: signal handlers, `free`/`realloc` internals, and paths that succeed or report "not found" after an internal call failed. | core |
| MUSL-ERR-004 | Do every fallible step before the point of no return, reserving resources in advance, and publish the change last, so a failure leaves the shared structure exactly as it was. | core |
| MUSL-ERR-005 | In the dynamic linker, send every error through one reporter whose behaviour depends on the phase: before run time, print and remember the failure so startup can report everything and exit 127; at run time, set `dlerror` and `longjmp` to the transaction's rollback. | local |
| MUSL-ERR-006 | Record stream failure as sticky `F_ERR`/`F_EOF` bits, zero the write pointers on a write error so callers detect it by testing `!f->wpos`, and inside a formatting call stop emitting once in error and restore the caller's earlier error bit at the end. | local |
| MUSL-ERR-007 | Correct a kernel result that departs from POSIX (or a known kernel or vdso bug) in the wrapper itself, in a line or two next to the call, with a comment when the reason is not obvious. | core |
| MUSL-ERR-008 | When an operation must be applied to every thread and fails on one after succeeding on another, kill the process with SIGKILL instead of returning with inconsistent state. | local |
| MUSL-ERR-009 | Carry a forked or cloned child's setup failure back to the parent as an errno value written to an `O_CLOEXEC` pipe; for children that go on to exec, success closes the pipe with nothing written. | local |
| MUSL-ERR-010 | Treat a missing configuration or system file as empty and fall back to a safe built-in default, naming the "absent" errnos explicitly and still failing on any other open error. | core |
| MUSL-ERR-011 | On any password-hashing failure, return a fixed string that can never equal a valid hash or the input setting; never NULL and never a partial result. | local |
| MUSL-ERR-012 | Report maths errors only through IEEE floating-point exception flags, never errno, producing exceptional results through small `__math_*` helpers that compute them with a real floating-point operation behind a barrier. | local |
| MUSL-ERR-013 | Raise a required side-effect exception (inexact, underflow, overflow, invalid) on a path that skips the arithmetic by evaluating a throwaway expression through `FORCE_EVAL`, with a comment naming the exception. | local |
| MUSL-ERR-014 | Produce NaN and invalid results by arithmetic on the inputs (`x - x`, `x + y`, `(x*y)/(x*y)`), and order checks and barriers so no spurious exception is raised. | local |
| MUSL-ERR-015 | Install files by writing a temporary next to the destination and renaming it into place, removing the temporary on any failure. | local |

**MEM: Memory and ownership**

| ID | Rule | Strength |
|---|---|---|
| MUSL-MEM-001 | Keep malloc replaceable: route library-internal allocations whose memory never reaches the application to the hidden `__libc_*` allocator by `#define` at the top of the file, define every allocator name the file must not use to `undef`, and when the application has replaced malloc, disable paths that would mix the two allocators. | core |
| MUSL-MEM-002 | Allocate only where the interface hands memory to the caller; do intermediate work, waiter records and queue nodes in automatic or caller-supplied storage. | core |
| MUSL-MEM-003 | Make an object and everything with the same lifetime one allocation freed by one call (FILE + cookie + buffer; result records + their strings; thread stack + TLS + descriptor). | core |
| MUSL-MEM-004 | Reserve static storage or pre-built static objects for the common case, allocate only when nothing built-in fits, and check "is this allocated?" before freeing. | core |
| MUSL-MEM-005 | In mallocng, keep allocator metadata out of band, validate every pointer-to-metadata lookup by back-pointer cross-checks and a per-process random secret, and pack the small in-band header into fixed bytes below the user pointer with one meaning per bit field. | local |
| MUSL-MEM-006 | Rotate where an allocation starts within its slot on each reuse, and invalidate the header on free, so a freed address is not handed out again at once and a double free or stale header is likely to trap. | local |
| MUSL-MEM-007 | Grow buffers and heap areas geometrically, through a temporary pointer so a failed `realloc` keeps the old block, and bound the growth by a cap on the step or on the size. | core |
| MUSL-MEM-008 | Use `brk` only defensively: refuse to extend across the stack, fall back to mmap when brk fails, stop using brk after a failure, and make the public `brk`/`sbrk(non-zero)` fail so applications cannot race the allocator. | local |
| MUSL-MEM-009 | Keep loaded long-lived objects in append-only lists that are never freed, and retire entries by flag instead of unlinking, so readers can walk the list without a lock. | local |
| MUSL-MEM-010 | Load read-only data files through one shared mmap helper that opens them `O_RDONLY\|O_CLOEXEC\|O_NONBLOCK` and maps them read-only. | local |

**TYP: Types and data layout**

| ID | Rule | Strength |
|---|---|---|
| MUSL-TYP-001 | Handle bytes as `unsigned char`: walk text through `const unsigned char *`, or convert an `int` character argument with `(unsigned char)c`, before comparing or indexing. | core |
| MUSL-TYP-002 | Keep kernel-interface structures as private types with userspace field types, separate from the public type for the same concept, and translate between them field by field into a zero-initialised compound literal (or a zeroed object); never cast one to the other. | core |
| MUSL-TYP-003 | Decode external binary data with its byte order made explicit: assemble fixed-order fields from bytes with shifts, and for formats that may arrive in either order, detect the order from the magic number and byte-swap; never rely on host order or overlay a struct on the buffer. | local |
| MUSL-TYP-004 | Build constant data at compile time as `const` tables: designated initializers or small table-building macros, `\0`-separated string tables walked linearly instead of pointer arrays, and large or generated tables in their own data files; never construct a fixed table at run time. | core |
| MUSL-TYP-005 | Keep public types the application must not look inside free of implementation fields: expose a pointer to an incomplete struct, or opaque storage sized and aligned for the ABI that the library maps to named fields internally; and where a struct's layout is fixed by an ABI, pin its size with computed padding and mark the fixed regions with comments. | core |
| MUSL-TYP-006 | Pack a lock's or lifecycle's whole state into one `int` updated only by CAS or swap, with reserved bit patterns or enumerated values for each state, and store the process-shared choice pre-encoded as the futex private-flag value. | local |
| MUSL-TYP-007 | Give every stream buffer that `ungetc` can reach `UNGET` bytes of slack below `buf`, so pushback is a pointer decrement into storage that already exists. | local |
| MUSL-TYP-008 | Reinterpret floating-point bits only through unions (compound-literal macros, local unions, or the shared `union ldshape`), never through pointer casts or `memcpy`, and describe the long double layout once, selected by `LDBL_MANT_DIG`, `LDBL_MAX_EXP` and `__BYTE_ORDER`, ending in `#error`. | core |
| MUSL-TYP-009 | Declare floating intermediates as `double_t`/`float_t`, choose rounding constants by `FLT_EVAL_METHOD`, and narrow explicitly with `eval_as_double`/`eval_as_float` where the result is returned. | local |

**MAC: Macros and preprocessor**

| ID | Rule | Strength |
|---|---|---|
| MUSL-MAC-001 | Make configuration switches always-defined compile-time constants (0/1 macros, syscall-number equalities, `sizeof` tests) and choose between branches with a plain `if`, not `#if`, whenever both branches compile on every target. | core |
| MUSL-MAC-002 | Let a platform header announce that it supplies a primitive or value by defining a macro of the same name (`#define a_cas a_cas`), and have the shared header provide the default only under `#ifndef` that name, giving constants an arch may lack an unmatchable value rather than leaving them undefined. | core |
| MUSL-MAC-003 | When a header offers a function as a macro, keep the real function declared beside it and define it out of line, after `#undef` or with the name in parentheses so the body can reuse the macro. | core |
| MUSL-MAC-004 | Inside the implementation, rebind well-known names by macro to private objects or substitutes (`#define libc __libc`, `#define stdin (&__stdin_FILE)`, `#define malloc __libc_malloc`), placed in a private header or at the top of the file before any use, and never in installed headers. | core |
| MUSL-MAC-005 | Define a list of keys and values once, in a header made only of `E(key, value)` lines, and include it several times under different `E` definitions to build each matching table. | local |
| MUSL-MAC-006 | Keep a disabled alternative form of a block beside the active one under `#if 0`/`#if 1` (with `#else`), with a comment when the reason is not obvious, rather than deleting it. | core |
| MUSL-MAC-007 | Gate each non-ISO declaration in a public header by testing the user's feature-test macros directly, with no layer of derived internal `__USE_*` macros; `features.h` only normalises the inputs. | local |
| MUSL-MAC-008 | Define portable spellings of newer keywords (`__restrict`, `__inline`, `_Noreturn`) once in `features.h`, and use only those spellings in public headers. | local |
| MUSL-MAC-009 | Wrap every header that declares functions in `extern "C"` just inside the include guard, and adjust definitions C++ would reject (`NULL`, `wchar_t`, `pthread_t`, function-shadowing macros) with `#ifdef __cplusplus` beside them. | local |
| MUSL-MAC-010 | Guard every compiler attribute in a public header with `#ifdef __GNUC__` (or a version test), spell it in the reserved double-underscore form where it is an identifier, and leave out attributes that are only diagnostic. | local |

**PRT: Portability and configuration**

| ID | Rule | Strength |
|---|---|---|
| MUSL-PRT-001 | Never test architecture names in generic code: select by the property that matters (standard limit macros, `__LONG_MAX`, `__BYTE_ORDER`, `LDBL_*`, constant equality), end each width or format chain with `#error`, and reach real arch differences only through fixed-name arch headers or same-named replacement source files. | core |
| MUSL-PRT-002 | Call the newest kernel interface first and fall back only when the result is exactly the error that means "not supported" (`-ENOSYS`, or the one errno a given call uses for that); emulate only flags the fallback can honour and reject the rest with `EINVAL`; cache a costly probe in a `static volatile` that starts at -1. | core |
| MUSL-PRT-003 | Detect kernel capability at compile time by whether a `SYS_*` number is defined, falling back to the general form (`*at` with `AT_FDCWD`, `*2` with a zero flag, the multiplexed call), and fold legacy and variant syscall names into one canonical name in `syscall.h` so callers use one name. | core |
| MUSL-PRT-004 | On 32-bit targets with time64 syscalls, use the `_time64` syscall only when it is the native one or the value does not fit 32 bits, fall back on `-ENOSYS`, then clamp the value if it is a timeout or fail with `ENOTSUP` if it is a setting. | core |
| MUSL-PRT-005 | Pass 64-bit offsets and lengths to syscalls only through the per-arch `__SYSCALL_LL_E`, `__SYSCALL_LL_O` or `__SYSCALL_LL_PRW` macros, or an explicit `(long)(x), (long)(x>>32)` split where the kernel defines one. | local |
| MUSL-PRT-006 | When an `f*` syscall returns `EBADF` but `F_GETFD` shows the fd is valid (an `O_PATH` fd on an old kernel), retry through the `/proc/self/fd/N` path built by `__procfdname`. | local |
| MUSL-PRT-007 | Use the toolchain features the build requires (`weak`, `hidden`, `alias`, inline asm) unguarded, through short wrapper macros defined once, and guard every other compiler extension (`noinline`, `always_inline`, `__builtin_expect`, `__may_alias__`, `protected`) with a `__GNUC__` test and a working fallback. | core |
| MUSL-PRT-008 | Keep build configuration out of the source: configure writes only make variables (`config.mak`), there is no `config.h` and no `HAVE_*` macro, and the only `-D` flags it adds name a specific compiler defect. | local |
| MUSL-PRT-009 | Compile the library as freestanding C99 against only its own headers (`-std=c99 -ffreestanding -nostdinc`), with its private headers first on the include path. | local |
| MUSL-PRT-010 | Probe every optional compiler and linker flag in configure with a tiny compile (`tryflag`/`tryldflag`), after first making unknown flags hard errors so a probe cannot pass falsely. | local |
| MUSL-PRT-011 | In the maths library, choose arch fast paths at compile time from compiler-predefined ISA macros, and do no runtime CPU dispatch. | local |
| MUSL-PRT-012 | Make each long double source a three-way `#if` on the format: a one-line call to the double function when long double is double, then the ld80 and ld128 versions (one shared branch when the code allows). | local |
| MUSL-PRT-013 | Give FPU-less and soft-float targets do-nothing fenv functions that report success and `FE_TONEAREST`, and in generic code never assume an optional `FE_*` macro is defined: guard each use with `#ifdef`. | local |
| MUSL-PRT-014 | Put every type-punned word access behind `#ifdef __GNUC__` with a `__may_alias__` typedef, and keep a plain byte loop after it that is correct on its own. | local |

**INV: Invariants and assertions**

| ID | Rule | Strength |
|---|---|---|
| MUSL-INV-001 | Never use `assert` in library code: state invariants, preconditions and safety arguments as comments where they hold, and compile out the asserts in imported code. | core |
| MUSL-INV-002 | Keep a cheap release-mode check for conditions that should be impossible, label it as a guard, and when it fires with no safe way to report (heap corruption, undefined-behaviour misuse, failed "cannot fail" setup), crash at once with `a_crash()`; end every no-return path in a construct that cannot return. | core |
| MUSL-INV-003 | Check contracts at compile time: `#error` for a missing mandatory primitive or an unsupported setting, negative-array-size typedefs for size assumptions, and configure-time compile tests that refuse a toolchain with the wrong ABI or floating-point semantics. | core |
| MUSL-INV-004 | Keep every maths function correct in every rounding mode and preserve the sign of zero on every path, with a comment where directed rounding or the sign of zero is handled. | local |
| MUSL-INV-005 | Make warnings that flag constraint violations or real type errors hard errors, and keep purely stylistic warnings optional and non-fatal. | local |

**CTL: Function shape and control flow**

| ID | Rule | Strength |
|---|---|---|
| MUSL-CTL-001 | Route shared exits through forward `goto` to named tail labels: cleanup that releases exactly what was acquired, error labels that set `errno` once and fall through to the general cleanup, and shared tails inside dispatch switches, with error-only tails in an `if (0) { ... }` block after the normal path. | core |
| MUSL-CTL-002 | Write scanning loops as `for` statements with an empty body, where the condition does the test and the increment does the step. | core |
| MUSL-CTL-003 | Dispatch on the argument-reduction quadrant with `switch (n&3)`, writing the last case as `default:`. | local |

**STA: State and reentrancy**

| ID | Rule | Strength |
|---|---|---|
| MUSL-STA-001 | Keep process-wide libc state in one hidden struct reached through the `libc.x` macro, and fill it once at startup. | core |
| MUSL-STA-002 | Keep per-thread state (errno, locale, cancellation, dlerror, h_errno) as fields of the thread descriptor reached through the thread pointer, and act on another thread's kernel id only under that thread's `killlock`. | core |
| MUSL-STA-003 | When a helper without a locale parameter must run under a fixed encoding or a stream's bound locale, swap the thread's locale pointer for the call and restore it on every exit path; where an `_l` variant exists, pass the locale instead. | local |
| MUSL-STA-004 | Declare each internal lock word as `volatile int name[1]`, take it with `LOCK(name)`/`UNLOCK(name)`, and guard each module's mutable global state with one file-static lock. | core |
| MUSL-STA-005 | Make every module that holds a lock or cache across `fork` reachable from `fork`, either as an exported `const` pointer `__<name>_lockptr` or an `__<name>_atfork(int who)` hook; `fork` takes them in a fixed order and the child writes each lock's initial value rather than unlocking. | core |
| MUSL-STA-006 | Never hold a library-global lock while calling a user-supplied callback; release it around each call, retake it afterwards, and re-check state, refusing late registrations once the list is finished. | local |
| MUSL-STA-007 | Compute one "secure mode" flag at startup from kernel-supplied credentials, and consult it before using any environment-supplied path or search list. | core |
| MUSL-STA-008 | Skip internal locking entirely while the process is single-threaded: a global `need_locks` flag turns on at the first thread and is cleared lazily, objects that can never be shared carry `lock = -1`, and hot paths test the flag before any atomic. | core |
| MUSL-STA-009 | Disable thread cancellation around any span that holds a resource across a cancellation point or must finish or roll back, saving the caller's state and restoring exactly that state on every exit. | core |
| MUSL-STA-010 | Mark each cancellation point by issuing its blocking syscall through `syscall_cp`/`__syscall_cp` (or a `_cp`-suffixed primitive), use the plain form everywhere else including cleanup, and act on cancellation only before the syscall starts or after it fails with `EINTR` with no side effect. | core |
| MUSL-STA-011 | Block application signals before taking any internal lock that an async-signal-safe function may also take, restore the saved mask after release, and block all signals, internal ones included, where even cancellation or synccall must not interrupt. | local |
| MUSL-STA-012 | Hide implementation-internal signals (32-34) at every application-facing boundary: reject them in `sigaction`/`sigaddset`/`sigdelset`, leave them out of `sigfillset`, strip them from returned masks, and unblock them before any application handler can see a ucontext. | local |
| MUSL-STA-013 | Make release safe against self-synchronised destruction: after the atomic that releases the last user, touch nothing of the object except a wake on its address, and make destroy and unmap paths wait on the vm lock for in-flight unlockers. | local |
| MUSL-STA-014 | In a `CLONE_VM\|CLONE_VFORK` spawn child, reset every handled signal before unblocking, use raw syscalls instead of library wrappers that touch shared state, and report failure to the parent through a close-on-exec pipe. | local |
| MUSL-STA-015 | Lock a stream with the scoped macro pair `FLOCK(f)`/`FUNLOCK(f)` in the same block on every path, and put shared work in an `_unlocked` worker that the public function wraps. | local |
| MUSL-STA-016 | Apply process-wide attributes that Linux keeps per thread (uids, gids, supplementary groups, rlimits) to every thread through `__synccall`, gathering the result in a stack context struct. | local |
| MUSL-STA-017 | Keep the maths library free of mutable global state: all tables `const`, and the one standard-required global (`signgam`) written only by non-reentrant wrappers around reentrant `_r` cores. | local |

**LIM: Limits and input validation**

| ID | Rule | Strength |
|---|---|---|
| MUSL-LIM-001 | Range-check an integer with one unsigned comparison of its offset from the low bound (`(unsigned)x - lo < n`, `x > 2U`), so negative and too-large values fail the same test. | core |
| MUSL-LIM-002 | Rule out overflow before the arithmetic: compare in divide-the-limit or subtract-from-the-limit form, cap object sizes and offsets at `PTRDIFF_MAX`/`SSIZE_MAX`-derived limits, check bounded counters before incrementing, and fail with the specified error (or saturate into a value the next step rejects). | core |
| MUSL-LIM-003 | Size fixed buffers from type widths or a named limit plus a stated constant, check input against that same limit before copying, and say where the size comes from when the expression does not show it. | core |
| MUSL-LIM-004 | Treat data from outside the process (kernel aux vectors, ELF dynamic sections, other processes, network packets, message catalogues) as hostile: check every length, offset and index against the end or the table size before reading, ignore unknown keys, and reject replies that do not match the request. | core |
| MUSL-LIM-005 | Walk nesting driven by input with a loop and a capped explicit stack or iteration counter, or give recursive descent an explicit depth budget, and treat exhausting it as an error. | local |
| MUSL-LIM-006 | Give every collection filled from outside data a named maximum and stop at it, and cap the length of untrusted input at the format's maximum with a bounded scan before doing other work. | core |
| MUSL-LIM-007 | Handle overlong lines and tokens deliberately: truncate the stored copy but consume input to the token's true end, or discard the whole item; never act on the first N bytes as if they were the whole line. | local |
| MUSL-LIM-008 | Reject or filter names and values that could change the shape of a path or corrupt a later format (leading dot, slash, overlong, format delimiters) before using them. | local |
| MUSL-LIM-009 | Bound the total work of password hashing by capping key length and iteration count before the loop, and state the cost formula beside the limits. | local |
| MUSL-LIM-010 | Match patterns with algorithms whose time is linear in the subject, and use a backtracking engine only for features that need one. | local |
| MUSL-LIM-011 | When the kernel's argument type is narrower than the POSIX type, adapt at the wrapper: clamp where a shorter or saturated value is still correct, and reject where the kernel would misread the value. | core |
| MUSL-LIM-012 | Publish implementation limits as fixed constants chosen by the library and stated in its headers, never derived from the build host, grouped by origin (implementation choice, arbitrary, standard minimum). | local |

**PRF: Performance idioms**

| ID | Rule | Strength |
|---|---|---|
| MUSL-PRF-001 | Prefer smaller code and memory over speed or completeness on rare paths, keep the default build size-leaning with only named hot components optimised for speed, and state each trade-off in a comment. | core |
| MUSL-PRF-002 | Test the common case first and return early (ASCII input, short needle, uncontended lock, already-initialised state, normal floating input through one `predict_false` range test), and for hot locking primitives put the uncontended path in a `static inline` and the contended path in a `__noinline__` function. | core |
| MUSL-PRF-003 | Scan strings a word at a time with the `HASZERO` bit trick, and only after an alignment loop, so no read crosses into a word beyond the terminator. | local |
| MUSL-PRF-004 | Before a futex wait, spin a bounded number of times (100) only while nobody is already waiting, and track waiters so the release path makes a wake syscall only when someone waits. | local |
| MUSL-PRF-005 | Make the allocator avoid touching memory it does not need: skip zeroing memory known to be fresh from mmap, memset only non-zero pages of large blocks, and activate slots only up to the next page boundary. | local |
| MUSL-PRF-006 | Write FMA and non-FMA evaluation as alternative `#if __FP_FAST_FMA` paths, and leave table fields that only the non-FMA path needs out of the FMA build. | local |
| MUSL-PRF-007 | Send independent DNS queries to all nameservers at once and accept the first valid answer for each, instead of trying servers or record types one after another. | local |

**DOC: Comments and documentation**

| ID | Rule | Strength |
|---|---|---|
| MUSL-DOC-001 | Comment only what the code cannot show (a hazard, an ordering constraint, a standards requirement or gap, a deliberate departure, a kernel or toolchain bug, a safety argument), and give thin wrappers and ordinary functions no comments or header blocks. | core |
| MUSL-DOC-002 | Define a non-trivial protocol, algorithm, data format or grammar in a block comment at the top of the file or immediately before the code it governs. | core |
| MUSL-DOC-003 | Keep an imported file's upstream notice intact with a provenance line (`/* origin: FreeBSD <path> */`, the upstream file name, or the upstream copyright and SPDX line), and add a short attributed note when the file was changed for musl. | local |
| MUSL-DOC-004 | Annotate each numeric constant with its exact bit pattern and each approximation with its error bound, and decode magic thresholds in a trailing comment. | local |
| MUSL-DOC-005 | Mark every known gap in shipped code with `FIXME` or `TODO` at the site, stating the problem unless the marker sits on an obvious stand-in. | core |
| MUSL-DOC-006 | Comment each non-obvious build flag or configure check with the hazard it prevents, citing the toolchain bug where there is one. | local |

**TST: Testing and debug support**

| ID | Rule | Strength |
|---|---|---|
| MUSL-TST-001 | Give debuggers a rendezvous: publish a state struct through the program's `DT_DEBUG` entry and call an exported empty function after every change to the loaded-object list, with the state marked in-change or consistent around it. | local |
| MUSL-TST-002 | After computing each password hash, run a built-in known-answer test from the same scope and return failure unless both the real computation and the self-test succeed. | local |
| MUSL-TST-003 | Generate debugger unwind information for hand-written assembly with a build-time preprocessor enabled only in debug builds, instead of annotating each assembly file by hand. | local |

## MOD: Module structure

### MUSL-MOD-001: Put each public function in its own source file named after it, together only with its own aliases and its trivial variants (`_l`, `_unlocked`); give each float, double and long double variant and each internal kernel a file of its own.

- **Rationale:** a static link pulls in whole object files, so the file is the unit of size: a program
  links only the functions it calls. The file name tells a reader where a symbol lives, and each
  variant can be overridden per architecture on its own (MUSL-MOD-005). One function per file is
  also what makes the weak-hook scheme of MUSL-MOD-002 work.
- **Evidence:**
  - `src/string/strlen.c:10`: the file defines only `strlen`.
  - `src/ctype/isdigit.c:4-14`: `isdigit`, its `__isdigit_l` and the `isdigit_l` alias, nothing else.
  - `src/stdio/fputs.c:4-10`: `fputs` plus its `fputs_unlocked` alias.
  - `src/unistd/getpid.c:4`: one three-line wrapper per file.
  - `src/math/sin.c:45`, `src/math/sinf.c:26`, `src/math/sinl.c:4`: the three precisions in three
    files; `src/math/__sin.c:52`: the kernel in its own `__sin.c`.
  - `src/complex/cabs.c:3`: the same split in complex.
  - `src/exit/abort_lock.c:3`: a file holding a single variable, `volatile int __abort_lock[1];`.
  - `src/env/__environ.c:3-6`: one variable and its three aliases.
  - Search: of 1537 generic `.c` files under `src/` (arch sub-folders excluded), 1330 define a
    function whose name is the file's base name; most of the rest define `__`-prefixed or
    `FILE *`-returning names the pattern misses, or are the grouped files below.
  - Accepted groupings, each over one shared object or worker: `src/stdlib/strtol.c:9,22-47` (the
    whole integer `strto*` family over one static `strtox`); `src/stdio/ext.c` (`__fsetlocking` and
    friends); `src/linux/epoll.c:7-36` (the `epoll_*` calls); `src/linux/mount.c:4-17` (`mount`,
    `umount`, `umount2`); `src/fenv/fenv.c:1-40` (all dummies for archs without fenv, always
    replaced together).
- **Check:** list each file's external definitions. A violation is a file holding several unrelated
  public functions, a public function in a file named for something else, or `foo`, `foof` and
  `fool` defined together. A family sharing one `static` worker or one kernel object is the accepted
  exception.
- **Applies when:** a library is linked statically, or its units are meant to be cut out, replaced
  or audited one at a time.
- **Don't apply when:** the code is an application or plugin always linked whole, the build relies
  on `-ffunction-sections --gc-sections` or LTO, or the language links by module rather than by
  object file.
- **Strength:** core
- **Basis:** both (`src/exit/exit.c:12-13` states the linkage reasoning; otherwise practised)
- **Transfer:** C-family

### MUSL-MOD-002: Make optional subsystems link-time optional: call them through a hook that the caller binds with `weak_alias` to a local no-op (or zero datum), and let the subsystem's own file supply the strong definition.

- **Rationale:** a statically linked program that never uses stdio, threads, AIO or `atexit` does
  not drag their code in. The core path still calls the hook, which resolves to an empty function,
  so there is no configuration flag and no run-time "is X present" test. The same mechanism lets
  one set of objects serve both static and dynamic linking: the static default is a weak alias of
  a `static` function and the dynamic linker defines the hook strongly, with no `#ifdef SHARED`.
- **Evidence:**
  - `src/exit/exit.c:8-16`: `static void dummy()` weak-aliased to `__funcs_on_exit`,
    `__stdio_exit`, `_fini`; comment at 12-13 says `atexit.c` and `__stdio_exit.c` override them.
  - `src/env/__libc_start_main.c:10-16`: dummies for `_init` and `__init_ssp`.
  - `src/thread/pthread_create.c:10-18`: `dummy_0` weak-aliased to `__acquire_ptc`,
    `__pthread_tsd_run_dtors`, `__do_orphaned_stdio_locks`, `__dl_thread_cleanup` and others.
  - `src/thread/pthread_create.c:221-225`: weak data too, "pthread_key_create.c overrides this".
  - `src/process/fork.c:36-45`: `dummy` aliased to `__fork_handler`, `__malloc_atfork`,
    `__aio_atfork`, `__pthread_key_atfork`, `__ldso_atfork`.
  - `src/stdio/fflush.c:3-6`: "stdout.c will override this if linked".
  - `src/mman/mmap.c:8-9`: `dummy` aliased to `__vm_wait`, so mmap does not pull in threads.
  - `src/unistd/close.c:6-11`: `dummy` returning fd, aliased to `__aio_close`.
  - `src/malloc/calloc.c:27-31`: `allzerop` aliased to `__malloc_allzerop`.
  - Static/dynamic split: `src/env/__init_tls.c:82,153` (`static_init_tls` weak-aliased to
    `__init_tls`) against the strong empty `ldso/dynlink.c:1631-1633`;
    `src/env/__libc_start_main.c:59-67` against `ldso/dynlink.c:1617-1623`; `src/exit/exit.c:20-28`
    (`libc_exit_fini`) against `ldso/dynlink.c:1467`.
  - Search: `weak_alias(dummy` appears in 27 files across env, exit, linux, locale, mman, process,
    stdio, thread, time and unistd.
- **Check:** for each call from a core path into an optional feature, see whether the caller
  declares a weak default and the feature's own file defines it strongly. A violation is an
  unconditional strong reference that pulls an unused subsystem into every static link, a run-time
  "initialised" flag doing the same job, an `#ifdef` build switch, or `#ifdef SHARED` in generic
  code.
- **Applies when:** the library is statically linked, has many optional parts, binary size matters,
  and the toolchain has reliable weak symbols.
- **Don't apply when:** the code ships only as a shared object, the toolchain lacks weak symbols, or
  a silent no-op on a missing provider would hide a bug.
- **Strength:** core
- **Basis:** both (comments at `src/exit/exit.c:12-13`, `src/stdio/fflush.c:3`,
  `src/thread/pthread_create.c:221`)
- **Transfer:** C-specific

### MUSL-MOD-003: Declare internals shared within one area in a private header in that area's folder, and internals shared across areas in `src/internal`; mark every such declaration `hidden` and never put one in a public header.

- **Rationale:** internal cross-file helpers need one shared prototype but must not become exported
  symbols or part of the application's namespace. `hidden` keeps them out of the dynamic symbol
  table and lets calls bind directly; the include path shows how far an interface reaches.
- **Evidence:**
  - `src/time/time_impl.h:3-11`: every time-internal prototype `hidden`.
  - `src/passwd/pwf.h:11-15`: `__getpwent_a`, `__getpw_a` and the rest, all `hidden`.
  - `src/prng/rand48.h:4-5` and `src/search/tsearch.h:13`: the same in prng and search.
  - `src/network/lookup.h:46-53`: `__lookup_serv`, `__lookup_name`, `__dns_parse` and others `hidden`.
  - `src/crypt/crypt_des.h:10-11`: `__des_setkey`, `__do_des` shared by two crypt files.
  - `src/regex/tre.h:194-195,225`: hidden allocator functions shared by the regex files.
  - `src/multibyte/internal.h:6`: `extern hidden const uint32_t bittab[]`.
  - `src/stdio/getc.h:1-22`: static helpers shared only by the getc files, kept in `src/stdio`.
  - Cross-area: `src/internal/stdio_impl.h:54-60`, `src/internal/libm.h:233-236`,
    `src/internal/complex_impl.h:5,19-20` (includes `libm.h`, adds hidden complex helpers).
  - `src/malloc/mallocng/meta.h:9`, `src/malloc/mallocng/glue.h:61`: the imported allocator spells
    out `__attribute__((__visibility__("hidden")))` instead of the macro, same effect.
  - Search: `hidden` appears in no file under `include/`. A search for non-`hidden` function
    prototypes in `src/internal/*.h` finds only `__overflow`/`__uflow`
    (`src/internal/stdio_impl.h:72`) and `__tls_get_addr` (`src/internal/pthread_impl.h:141`), which
    are exported ABI by design.
- **Check:** list every non-static function or object used by more than one file. Each must be
  declared in a private header (area folder or `src/internal`) that public headers never include,
  with hidden visibility. A violation is an internal helper prototyped in an `include/` header,
  declared with default visibility, prototyped ad hoc in each `.c` file, or an area-only helper
  placed in the global internal folder.
- **Applies when:** building a shared library whose exported symbol set is part of the ABI, with
  internal interfaces at several reach levels.
- **Don't apply when:** a static-only program, a single-module program, or a language with
  module-level privacy.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MOD-004: Shadow a public header with a private header of the same name under `src/include` that includes the public one by relative path and adds only hidden internal declarations.

- **Rationale:** implementation files write a plain `#include <stdlib.h>` and see the internal
  prototypes (`__putenv`, `__libc_malloc`) with no separate "internal" include to remember, while
  the installed header stays clean. The include path puts `src/include` ahead of `include`.
- **Evidence:**
  - `src/include/stdlib.h:4-17`: includes `"../../include/stdlib.h"`, then only `hidden` prototypes.
  - `src/include/errno.h:4-12`: wraps the public header and redefines `errno` onto a hidden accessor.
  - `src/include/time.h:4-11`, `src/include/resolv.h:4-10`, `src/include/pthread.h:4-20`: the same
    shape for time, DNS and threads.
  - `Makefile:50`: `-I$(srcdir)/src/include` comes before `-I$(srcdir)/include`.
  - Users across areas: `src/env/setenv.c:41` calls `__putenv`; `src/temp/mkstemp.c:5` calls
    `__mkostemps`; `src/time/gmtime.c:7` calls `__gmtime_r`; `src/network/res_query.c:8` calls
    `__res_mkquery`; `src/thread/pthread_join.c:35` calls `__pthread_join`. Each is declared only in
    the `src/include` shadow.
  - Search: all 20 headers under `src/include/` include their public counterpart by relative path.
- **Check:** for each internal header that extends a public one, confirm it has the public header's
  name, includes the public one first, and adds no public API. A violation is an internal prototype
  added to the installed header, or a differently named `foo_internal.h` that every file must
  remember to include.
- **Applies when:** a library ships public headers and needs extra private prototypes alongside the
  same names, and controls its own include path.
- **Don't apply when:** the build cannot control include-path order, or the public header is
  generated per consumer.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MOD-005: Let an architecture replace a generic source by a file of the same base name in a per-arch sub-folder, picked by the build's wildcard rules; when the override depends on an optional ISA feature, put the fast code under the feature macro and `#include "../<name>.c"` in the `#else`.

- **Rationale:** the portable C stays the single reference version and carries no `#ifdef ARCH`.
  Adding a file needs no build edit, and an arch supplies only what it can do better or what C
  cannot express. The `#include "../x.c"` fallback lets one arch file serve every sub-variant
  (soft-float, older ISA) with the very same generic source, not a copy. Where C cannot do the job
  at all, the generic file is an explicit stub or an empty placeholder.
- **Evidence:**
  - `Makefile:21-29`: `SRC_DIRS = … src/* …`, sources found by `$(wildcard …)`, and
    `REPLACED_OBJS = $(sort $(subst /$(ARCH)/,/,$(ARCH_OBJS)))` filtered out of `ALL_OBJS`.
  - `src/math/x86_64/sqrt.c:3-5`: the whole of `sqrt` as one instruction, overriding
    `src/math/sqrt.c`.
  - `src/fenv/powerpc64/fenv.c:27`: the arch `feclearexcept` replaces the dummy in `src/fenv/fenv.c:5`.
  - `src/math/x86_64/fma.c:3,11,19-21`: `#if __FMA__` … `#elif __FMA4__` … `#else #include "../fma.c"`.
  - `src/math/arm/sqrt.c:3,11-13`: VFP check, else `#include "../sqrt.c"`.
  - `src/fenv/arm/fenv.c:1-2`: soft-float build includes the generic dummies.
  - `src/thread/clone.c:4-7`: generic `__clone` returns `-ENOSYS`; `src/thread/x86_64/clone.s`
    supplies the real one.
  - `src/signal/restore.c:3-4`: "These functions will not work, but suffice for targets where …".
  - `src/process/vfork.c:8`: "vfork syscall cannot be made from C code", with
    `src/process/x86_64/vfork.s` as the real version.
  - `src/setjmp/setjmp.c`, `src/setjmp/longjmp.c`, `src/thread/syscall_cp.c`: zero-byte placeholders
    for arch-only files.
  - `src/string/x86_64/memcpy.s`: replaces `src/string/memcpy.c`.
  - Search: x86_64 override folders exist under crt, src/fenv, src/ldso, src/math, src/process,
    src/setjmp, src/signal, src/string, src/thread (50 files); 96 per-arch `.c` files contain
    `#include "../` (85 math, 10 fenv, 1 thread).
- **Check:** arch code sits in an arch folder under the same file name as the generic version, and
  every conditional override has an `#else` that includes the generic file. A violation is
  `#if defined(__x86_64__)` branches inside a generic file, an arch file under a different name
  (two definitions in the link), a hand-maintained source list, a conditional override with no
  fallback, or a fallback that copies the generic code.
- **Applies when:** a codebase targets several platforms that each optimise a different subset of
  otherwise generic functions, and the build can exclude files.
- **Don't apply when:** there is one target, only a few lines differ by platform (a hook duplicates
  less), or the tree holds files that must not all be built and wildcards would pick them up.
- **Strength:** core
- **Basis:** both (comments at `src/signal/restore.c:3-4`, `src/process/vfork.c:8`)
- **Transfer:** C-family

### MUSL-MOD-006: Put each architecture's header differences in a `bits/` fragment under `arch/<arch>/bits/` with an `arch/generic/bits/` fallback, choose between them only by include-path order, and write fragments with no include guard of their own.

- **Rationale:** public headers stay identical on every port. A port overrides a fragment by
  supplying a file of the same name, and because a generic fallback always exists every
  `#include <bits/x.h>` resolves without an arch `#ifdef`. A fragment is a piece of its parent
  header, so it relies on the parent's guard, `extern "C"` block and type requests.
- **Evidence:**
  - `Makefile:50`: `-I$(srcdir)/arch/$(ARCH) -I$(srcdir)/arch/generic …`, arch first.
  - `Makefile:200-204`: install rules try `arch/$(ARCH)/bits/%` before `arch/generic/bits/%`.
  - `arch/x86_64/bits/limits.h:1`: `#define PAGESIZE 4096`, overriding an empty generic file.
  - `include/sys/stat.h:30`: `#include <bits/stat.h>`, resolved per arch.
  - `arch/x86_64/bits/stat.h:4`: starts with `struct stat {` after a comment, no guard, no includes.
  - `arch/generic/bits/ipc.h:1`: `struct ipc_perm {`, no guard.
  - `arch/generic/bits/errno.h:1` with `include/errno.h:1-10`: the parent supplies the guard and
    includes the fragment.
  - Search: 10 of the 28 files in `arch/generic/bits` are empty; no arch/*/bits header (274) opens
    with an include guard; only one arch-name test in all of `include/` (`include/sys/epoll.h:53`).
  - Exceptions found: `arch/generic/bits/kd.h:1` passes through to `<linux/kd.h>`;
    `arch/riscv64/bits/user.h:1` includes `<signal.h>`; `arch/generic/bits/ioctl.h:115` includes
    `<bits/ioctl_fix.h>`.
- **Check:** look for `#ifdef __x86_64__`, `__arm__` and so on in shared public headers; each one
  belongs in a fragment. Every fragment name a port overrides must also exist under the generic
  directory. A fragment with its own guard, or included from more than one parent, breaks the
  pattern.
- **Applies when:** one codebase targets several ABIs whose constants and struct layouts differ.
- **Don't apply when:** there is one target, the differences are few enough that one conditional is
  clearer, or a fragment really is meant to be included from several places (then guard it).
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MOD-007: Define every shared public type once in a template (`alltypes.h.in`) expressed in three per-arch width macros, generate the per-arch header with one small sed rule, and let each public header request only the types it needs.

- **Rationale:** a header must declare `size_t` or `off_t` without pulling in another standard
  header's whole namespace. One definition per type, wrapped in a `__NEED_x`/`__DEFINED_x` guard,
  means each header gets exactly the types it asks for, never a redefinition. Three width choices
  per arch (`_Addr`, `_Int64`, `_Reg`) generate about 70 typedefs, and the generator is a
  15-line sed script readable in place.
- **Evidence:**
  - `include/alltypes.h.in:5-12`: `size_t`, `ptrdiff_t`, `register_t`, `time_t` written in the
    width macros.
  - `include/alltypes.h.in:93-95`: `#undef _Addr` / `_Int64` / `_Reg`, so they never reach users.
  - `arch/x86_64/bits/alltypes.h.in:1-3`: the three width macros for x86_64.
  - `tools/mkalltypes.sed:1-15`: the whole generator, turning each `TYPEDEF`/`STRUCT`/`UNION` line
    into a `__NEED_`/`__DEFINED_` guarded definition.
  - `Makefile:98-99`: arch template plus shared template through the sed script into
    `obj/include/bits/alltypes.h`.
  - `include/stdio.h:10-26`: `__NEED_FILE`, `__NEED_size_t` and others, then
    `#include <bits/alltypes.h>`.
  - Search: 70 headers in `include/` use `__NEED_`, 73 include `bits/alltypes.h`; all 18 arch
    `alltypes.h.in` files exist.
- **Check:** look for a type typedef'd in more than one header, a header that includes a whole other
  public header only for one type, per-target type tables that repeat every typedef, helper macros
  leaking out of the header, or generated headers committed to the tree.
- **Applies when:** a library ships many public headers that share basic types, the standard limits
  which names each header may expose, and targets differ in a few base widths.
- **Don't apply when:** there is one public header, or targets differ in ways a few width
  parameters cannot describe.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MOD-008: Duplicate a tiny stateless helper (a one-line macro or a few-line static function) in each file that needs it rather than sharing it through a header.

- **Rationale:** a five-line helper is cheaper to copy than to export: each file stays
  self-contained, needs no new internal symbol or header, and links only what it uses. Logic large
  enough to hold bugs is still shared.
- **Evidence:**
  - `src/time/clock_nanosleep.c:5`, `src/signal/sigtimedwait.c:5`, `src/thread/__timedwait.c:8`,
    `src/network/setsockopt.c:6`, `src/select/select.c:7`: the same `IS32BIT` macro defined
    separately in each file.
  - `src/passwd/getpwent_a.c:4-9` and `src/passwd/getgrent_a.c:4-9`: identical static `atou`.
  - `src/passwd/getpw_a.c:8` and `src/passwd/getgr_a.c:8`: identical static `itoa`.
  - `src/locale/catopen.c:12`, `src/locale/catgets.c:8`, `src/locale/catclose.c:7`: the same `V(p)`.
  - Search: `#define IS32BIT` appears in 18 files (thread, signal, time, select, mq, ipc, network,
    linux, stat) and in no header under `src/internal` or `src/include`; per-file `MIN`/`MAX` macros
    in 12 files across aio, misc, regex, stdio, string, thread.
- **Check:** small helpers (a few lines, no state) may be repeated per file; larger shared logic must
  not be. By this codebase's standard a violation is a new internal header created only to share a
  one-line macro; the opposite violation is a non-trivial algorithm copied between files.
- **Applies when:** the helper is trivial and stable, and link-time granularity matters.
- **Don't apply when:** the helper has logic whose bugs should be fixed once.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MOD-009: Adapt a self-contained subsystem or imported code to the library through one glue header of renaming macros, typedefs and inline wrappers, so the core files keep their own short or upstream names.

- **Rationale:** only the glue header knows how the host library spells things (symbol namespace,
  locks, mmap, allocator, ctype layer). The core files stay close to upstream or portable to another
  host, and re-syncing or comparing them is easier.
- **Evidence:**
  - `src/malloc/mallocng/glue.h:16-21`: "use macros to appropriately namespace these", then
    `#define ctx __malloc_context` and the rest.
  - `src/malloc/mallocng/glue.h:23-25` and `:38-40`: `malloc`/`free` become hidden libc names, `mmap`
    becomes `__mmap`.
  - `src/malloc/mallocng/glue.h:44-51,61-93`: `get_random_secret` and the lock primitives as inline
    functions.
  - `src/malloc/mallocng/meta.h:7`: the only file that includes `glue.h` (search).
  - `src/regex/tre.h:36-38`: upstream options fixed (`#undef TRE_MBSTATE`, `#define NDEBUG`).
  - `src/regex/tre.h:45,49,55-75`: `DPRINT` made a no-op, `tre_mbrtowc` mapped to `mbtowc`,
    `tre_isalnum` to `iswalnum` and the rest of the ctype layer.
  - `src/regex/tre.h:190-192,227-230`: TRE symbols renamed into `__tre_`; `xmalloc` and friends mapped
    to `malloc`.
- **Check:** in a vendored or portable subsystem, grep its implementation files for host-specific
  names; they should appear only in the glue header. A violation is upstream call sites edited one by
  one to local names, or host internals used directly in core files.
- **Applies when:** importing and keeping a substantial third-party component, or writing a component
  (allocator, parser) meant to live in more than one host.
- **Don't apply when:** the code is fully rewritten and no longer tracks upstream, or is tied to its
  host for good.
- **Strength:** local
- **Basis:** both (comment at `src/malloc/mallocng/glue.h:16`)
- **Transfer:** any language

### MUSL-MOD-010: Feed string, wide-string and fd sources to the stream engine by building a `FILE` on the stack with custom read or write hooks, so printf, scanf and the strto* parsers each exist once.

- **Rationale:** formatting and number scanning are the hardest code in the area. Making every
  source or sink look like a `FILE` means `vfprintf`, `vfscanf`, `__intscan` and `__floatscan` have
  one implementation each.
- **Evidence:**
  - `src/stdio/vsnprintf.c:40-49`: stack `FILE` with an `sn_write` sink, then `vfprintf`.
  - `src/stdio/vsscanf.c:20-24`: `string_read` source, then `vfscanf`.
  - `src/stdio/vdprintf.c:5-10`: fd sink, unbuffered.
  - `src/stdio/vswprintf.c:43-55` and `src/stdio/vswscanf.c:30-35`: wide-string versions.
  - `src/stdlib/strtol.c:10-13` and `src/stdlib/strtod.c:8-11`: `sh_fromstring` then `__intscan` /
    `__floatscan`.
  - `src/stdlib/wcstol.c:36-45`: a `FILE` whose `do_read` maps wide chars for `__intscan`.
  - `src/stdio/vfscanf.c:296,305`: scanf uses the same `__intscan` and `__floatscan`.
- **Check:** look for a second formatter or number parser, such as an `sprintf` that bypasses
  `vfprintf` or a `strtol` with its own digit loop.
- **Applies when:** one engine must serve several sources or sinks (memory, fd, callback).
- **Don't apply when:** the abstraction's per-character overhead is unacceptable and the duplicate
  can be tested against the main path.
- **Strength:** local
- **Basis:** practised (contract stated at `src/internal/shgetc.h:3-7`)
- **Transfer:** any language

### MUSL-MOD-011: Isolate code that runs before its own environment exists (before relocation, before the thread pointer) in explicit stages that use only static functions and inline syscalls, and enter each next stage through a barrier the compiler cannot see through.

- **Rationale:** the dynamic linker relocates itself and `__libc_start_main` sets up TLS and the stack
  protector. Calling an external function, reading a GOT entry, or letting the compiler hoist a
  thread-pointer load above the setup would crash.
- **Evidence:**
  - `ldso/dlstart.c:13-19,160-162`: stage 2 reached through `GETFUNCSYM`, an asm barrier.
  - `ldso/dlstart.c:117-119`: "Since we can't make function calls yet … it's simply inlined here".
  - `ldso/dynlink.c:1697-1706`: states what stage 2 may and may not touch.
  - `ldso/dynlink.c:1760-1762,1768-1772`: next stage called by symbolic lookup "as a barrier".
  - `ldso/dynlink.c:173-178`: own `dl_strcmp`, macro-substituted for `strcmp`.
  - `ldso/dynlink.c:1013-1023`: `dl_mmap` uses raw `__syscall`, not `mmap`.
  - `src/env/__libc_start_main.c:20-23,77-86`: `noinline` init plus `__asm__("" : "+r"(stage2) …)`,
    "Barrier against hoisting application code or anything using ssp or thread pointer".
  - `src/env/__init_tls.c:1`, `ldso/dynlink.c:2`: `#define SYSCALL_NO_TLS 1`, honoured by
    `arch/i386/syscall_arch.h:6`.
- **Check:** in bootstrap code, list every call and global access before the "environment ready"
  point. Any call through the PLT/GOT, any libc call, or any stage transition the optimiser could
  inline across is a violation.
- **Applies when:** writing loaders, startup code, pre-init paths or firmware.
- **Don't apply when:** ordinary code that runs after initialisation is complete.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### MUSL-MOD-012: Guard every public header with `#ifndef _PATH_H` derived from its path, never `#pragma once`; keep a commonly misnamed header only as a two-line redirect that emits `#warning` and includes the right one.

- **Rationale:** one guard spelling, in the reserved namespace, that every compiler understands.
  `assert.h` stays unguarded because it must be re-includable to honour `NDEBUG`. Programs that use a
  wrong path still build, but the warning tells their authors to fix it; legitimate alternative
  paths forward silently.
- **Evidence:**
  - `include/stdio.h:1-2`: `#ifndef _STDIO_H` / `#define _STDIO_H`.
  - `include/sys/socket.h:1-2`: `_SYS_SOCKET_H`, path folded into the name.
  - `include/assert.h`: no guard (23 lines).
  - `include/wait.h:1-2`: `#warning redirecting incorrect #include <wait.h> to <sys/wait.h>`, then the
    include.
  - Search: 163 of 183 headers in `include/` open with `#ifndef _…_H`; none uses `#pragma once`. The
    20 without are `assert.h`, `net/if_arp.h` (guard after a leading comment) and 18 one- or two-line
    forwarders. Six carry the `#warning redirecting` line: `wait.h`, `sys/errno.h`, `sys/fcntl.h`,
    `sys/poll.h`, `sys/signal.h`, `sys/termios.h`; legitimate aliases such as `memory.h` forward
    silently.
- **Check:** look for a header that declares anything itself without a guard, a guard name not
  derived from the path, `#pragma once`, or a compatibility alias for a wrong path that forwards
  with no diagnostic.
- **Applies when:** writing C headers that must work with any compiler, and keeping wrong paths that
  callers commonly use.
- **Don't apply when:** the project targets only compilers it controls and uses `#pragma once`
  throughout, or the alternative path is legitimate.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MOD-013: Build the whole library as one archive and ship the traditional extra libraries (`libm`, `libpthread`, `librt` and others) as empty archives so existing link lines still work.

- **Rationale:** one library means no question of which part holds a symbol and no ordering problems
  between libraries; empty archives keep `-lm -lpthread` working without splitting the code.
- **Evidence:**
  - `Makefile:64-65`: `EMPTY_LIB_NAMES = m rt pthread crypt util xnet resolv dl`.
  - `Makefile:170-172`: each built with `$(AR) rc $@` and no objects.
  - `Makefile:31`: `LIBC_OBJS` collects every `obj/src/%` and `obj/compat/%` object into the one libc.
- **Check:** look for build rules that split closely related code into several libraries for
  historical reasons alone.
- **Applies when:** replacing a system that is traditionally split, where callers' link lines name
  the old libraries.
- **Don't apply when:** the parts have different licences, sizes or load costs that justify a split.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## NAM: Naming

### MUSL-NAM-001: Give implementation and internal names a `__` prefix (plus a subsystem stem for shared internals) and mark them `hidden`; define a public function under its `__` name and export the public name with `weak_alias`, so library code never references a name from a higher namespace; leave file-static helpers unprefixed.

- **Rationale:** a strictly conforming ISO C or POSIX program may define its own `stpcpy`,
  `inet_aton` or `mmap`. Internal callers use the reserved name, so libc never binds to an
  application symbol and an ISO function never reserves a POSIX or extension name. The weak public
  alias can be overridden without breaking libc. Static helpers have no linkage and get short plain
  names.
- **Evidence:**
  - `src/include/features.h:6-9`: defines `weak`, `hidden`, `weak_alias`.
  - `src/string/stpcpy.c:10,29` with `src/string/strcpy.c:5`: ISO `strcpy` calls `__stpcpy`.
  - `src/stdio/fopen.c:26`: calls `__fdopen`, not `fdopen`.
  - `src/thread/pthread_mutex_lock.c:3,12`: `__pthread_mutex_lock` plus weak alias;
    `src/thread/mtx_unlock.c:9`: C11 wrapper calls `__pthread_mutex_unlock`.
  - `src/signal/sigaction.c:63,87` with `src/signal/signal.c:7`.
  - `src/mman/mmap.c:14,39` with `src/malloc/oldmalloc/malloc.c:188`: malloc calls `__mmap`.
  - `src/time/gmtime_r.c:16` with `src/time/gmtime.c:7`.
  - `src/network/inet_aton.c:7,41` with `src/network/lookup_ipliteral.c:16`.
  - `src/crypt/crypt_r.c:3,23` with `src/crypt/crypt.c:13`.
  - `src/errno/strerror.c:30,47`, `src/internal/libc.c:6-9`, `src/env/__environ.c:3-6`: data and
    functions exported under several public names.
  - Subsystem stems: `src/malloc/replaced.c:3-4` (`__malloc_replaced`) declared hidden at
    `src/internal/dynlink.h:116-118`; `src/regex/tre.h:190-192` renames imported names to `__tre_*`.
  - Unprefixed statics: `src/network/lookup_name.c:18`, `src/crypt/crypt_sha512.c:56`.
  - Search: `weak_alias(` in 198 files; 151 `weak_alias(__…` lines spread over 26 folders of
    `src/` plus `ldso`.
  - Exception seen: `src/stdio/vfprintf.c:600` calls `strnlen` directly.
- **Check:** list the calls each library function makes to other public names. A violation is a call
  to a plain public, application-overridable name, an ISO function depending on a POSIX-only public
  symbol, an unprefixed extern helper, a prefixed internal with default visibility, or a static helper
  given a namespace prefix it does not need.
- **Applies when:** a library shares a flat symbol namespace with its callers (C libraries, plugin
  hosts, runtimes), especially one implementing layered standards.
- **Don't apply when:** application code, or a language with real namespaces or modules.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-NAM-002: Provide variant, legacy and ABI-compatibility names (`_unlocked`, `_l`, `__isoc99_*`, `_IO_*`, `__xpg_*`, `__*_internal`, `drem`, `pow10`, `*64`) as `weak_alias` lines next to the one implementation, or as header macros, never as second copies or forwarding functions.

- **Rationale:** each variant costs one symbol and no code. The alias sits beside the implementation,
  so a reader sees at once that the behaviour is identical, and an application that defines the same
  name itself wins. Where a transitional API exists only because a type used to be narrow (`off_t` is
  64-bit everywhere), the names are macros and add no symbols at all.
- **Evidence:**
  - `src/stdio/fgets.c:49`: `weak_alias(fgets, fgets_unlocked)`.
  - `src/stdio/feof.c:13-14`: `feof_unlocked` and `_IO_feof_unlocked`.
  - `src/stdio/fscanf.c:14`: `__isoc99_fscanf`.
  - `src/string/strerror_r.c:19`: `__xpg_strerror_r`.
  - `src/stdlib/strtol.c:52-57`: `__strtol_internal` and the rest.
  - `src/ctype/isalpha.c:14`: `isalpha_l`.
  - `src/math/signgam.c:4-6`, `src/math/lgamma_r.c:283`, `src/math/exp10.c:24` (`pow10`).
  - `src/math/remainder.c:9` and `src/math/i386/remainder.c:12`: `drem`; the arch override repeats
    the alias.
  - `include/stdio.h:215-225` and `include/unistd.h:201-209`: `#define fopen64 fopen`,
    `#define lseek64 lseek` under `_LARGEFILE64_SOURCE`; `include/alltypes.h.in:29`: `off_t` is
    `_Int64` on every arch.
  - Search: 21 `weak_alias(…_unlocked)` and 12 `__isoc99_` aliases in `src/`; 16 headers use
    `_LARGEFILE64_SOURCE`.
- **Check:** look for wrapper functions whose whole body calls a same-behaviour function, separate
  `foo64` functions once the base type is wide enough, or an alias placed far from its target. An
  arch override of the target must repeat the alias.
- **Applies when:** several names must behave identically (standards or ABI compatibility).
- **Don't apply when:** the variant must differ (argument adaptation, locking), weak aliases are
  unavailable, or the base type can still be narrow on some supported configuration.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-NAM-003: State a variant's contract with a fixed suffix: `_cp` for a cancellation point, `_unlocked` for a worker that expects the lock held, `_l` for an explicit locale, `_r` for a caller-supplied buffer, `_a` for an internal worker that grows a caller-owned buffer, and `f`/`l`/`df` for the floating type.

- **Rationale:** the suffix tells the reader the threading, ownership or precision contract without
  reading the body. `_r`, `_l`, `_unlocked` and `f`/`l` come from the standards; musl extends the
  scheme to its own internals (`_cp`, `_a`, `__x_unlocked`, `__x_l`, `df`) and keeps every
  internal variant on it.
- **Evidence:**
  - `src/thread/__timedwait.c:32,63-70`: `__timedwait_cp`, and `__timedwait` as the same call with
    cancellation disabled.
  - `src/thread/pthread_mutex_timedlock.c:85` (not a cancellation point) uses `__timedwait`;
    `src/thread/sem_timedwait.c:25` (a cancellation point) uses `__timedwait_cp`.
  - `src/unistd/read.c:6`, `src/network/recvfrom.c:6`, `src/signal/sigtimedwait.c:15`: cancellation
    points call `syscall_cp`, `socketcall_cp`, `__syscall_cp`; `src/internal/syscall.h:48,59` define
    them.
  - `src/stdio/fseek.c:4,34-41`: `__fseeko_unlocked` worker, `__fseeko` takes the lock around it;
    `src/internal/stdio_impl.h:75-79`: the hidden `_unlocked` workers.
  - `src/time/strftime.c:216` (`__strftime_l`), `src/locale/strcoll.c:5` (`__strcoll_l`),
    `src/ctype/isdigit.c:9` (`__isdigit_l`).
  - `src/time/localtime_r.c:5`: `__localtime_r`.
  - `src/passwd/pwf.h:11-14`: `__getpwent_a` and friends, each taking `char **line, size_t *size`.
  - `src/internal/libm.h:235-250`: `__sin` (double), `__sindf(double)` returning float,
    `__sinl`; `src/internal/libm.h:260-271`: `__math_invalidf`, `__math_invalid`, `__math_invalidl`.
- **Check:** every blocking call in a function POSIX lists as a cancellation point uses a `_cp`
  primitive, and no `_cp` call appears in a non-cancellation-point function without cancellation
  disabled. A reentrant variant without `_r`, an `_a` function that does not hand its buffer back to
  the caller, or one family of type variants using mixed suffixes breaks the convention.
- **Applies when:** a function family has variants that differ by locking, cancellation, state,
  ownership or precision.
- **Don't apply when:** there is only one variant.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### MUSL-NAM-004: Name the cross-area private header that holds a subsystem's internal structures `<subsystem>_impl.h`, and each per-architecture hook header that a generic internal header includes `<topic>_arch.h`.

- **Rationale:** the file name tells a reader whether a header is a private implementation detail or
  an arch hook with a fixed contract that every port must supply.
- **Evidence:**
  - `src/internal/stdio_impl.h`, `pthread_impl.h`, `locale_impl.h`, `aio_impl.h`, `fork_impl.h`,
    `complex_impl.h`, and `src/time/time_impl.h`.
  - `src/internal/atomic.h:6` includes `"atomic_arch.h"`; `src/internal/syscall.h:7`
    `"syscall_arch.h"`; `src/internal/pthread_impl.h:14` `"pthread_arch.h"`; `src/internal/libm.h:8`
    `"fp_arch.h"`; `crt/crt1.c:6` and `ldso/dlstart.c:11` `"crt_arch.h"`.
  - Search: 17 of 19 arch folders hold exactly the four `atomic_arch.h`, `crt_arch.h`,
    `pthread_arch.h`, `syscall_arch.h` (aarch64 adds `fp_arch.h`, `arch/generic` has only the fallback).
  - Scope: area-local headers use plain names (`src/network/lookup.h`, `src/passwd/pwf.h`,
    `src/regex/tre.h`), as do some `src/internal` headers (`libm.h`, `shgetc.h`), and arch folders
    also hold `reloc.h`, `kstat.h`, `ksigaction.h` without the suffix. The rule covers only the two
    roles above.
- **Check:** a header that defines a subsystem's internal structs for use across areas without the
  `_impl` suffix, or an arch hook included by bare name from a generic header without `_arch`, breaks
  the convention.
- **Applies when:** a codebase has public, private and per-platform layers that readers must tell
  apart by file name.
- **Don't apply when:** the language's module system already marks visibility.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-NAM-005: In public headers, spell every identifier the standard does not name in the reserved namespace: `__x` for struct members, helper macros, inline-function parameters and internal types; omit parameter names from prototypes.

- **Rationale:** user code may legally use any name outside the reserved namespace. A header that adds
  a member called `pad` or a macro called `NEED_size_t` could clash with a valid program.
- **Evidence:**
  - `include/pthread.h:206-210`: `struct __ptcb { void (*__f)(void *); void *__x; struct __ptcb *__next; };`.
  - `include/signal.h:106`: `char __pad[…]`.
  - `arch/x86_64/bits/stat.h:12,21`: `__pad0` and `__unused[3]`.
  - `arch/x86_64/bits/io.h:1`: inline parameters `__val`, `__port`.
  - `include/math.h:55`: `static __inline unsigned __FLOAT_BITS(float __f)`.
  - `include/features.h:38`: `__REDIR`; `tools/mkalltypes.sed:1`: `__NEED_` / `__DEFINED_`.
  - `include/string.h:27,54`: `memcpy (void *__restrict, const void *__restrict, size_t)`,
    `strlen (const char *)`, no parameter names.
  - Search: 63 `__pad`/`__unused`/`__reserved`/`__opaque`/`__spare` members across `include/`,
    `arch/generic/bits` and `arch/x86_64/bits`.
- **Check:** look for any struct member, macro, inline-function parameter or prototype parameter name
  in a public header that is neither specified by a standard or documented extension nor reserved
  (leading `__`, or `_` plus a capital).
- **Applies when:** writing headers that third-party code includes.
- **Don't apply when:** the header is private to one project.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## API: Interface design

### MUSL-API-001: Build each function family from one worker and make every derived, legacy or untimed sibling a one-line call to the most general member that only adapts arguments.

- **Rationale:** the logic, including fallback syscalls, time64 handling and the edge cases the
  standards require, exists once, so a fix reaches every variant and the variants cannot drift. A
  null timeout means "forever" all the way down to the futex call, so blocking and timed waits share
  one wait path. musl states the reason in `cnd_wait.c` and `mtx_lock.c`: to avoid duplicating the
  return-value logic.
- **Evidence:**
  - `src/stdio/vsprintf.c:6`: `return vsnprintf(s, INT_MAX, fmt, ap);`. `src/stdio/printf.c:9`
    calls `vfprintf`; `src/stdio/fputc.c:6` calls `do_putc`.
  - `src/stdlib/strtol.c:21-49`: six public functions; four call `strtox` with a limit, two call
    `strtoll`/`strtoull`. `src/stdlib/atof.c:5` is `strtod(s, 0)`.
  - `src/string/strcpy.c:5` (`__stpcpy`), `src/string/strchr.c:5` (`__strchrnul`),
    `src/string/wcscasecmp.c:6` (`wcsncasecmp(l, r, -1)`), `src/multibyte/mblen.c:5` (`mbtowc`),
    `src/multibyte/wctomb.c:7` (`wcrtomb`), `src/stdlib/qsort_nr.c:13` (`__qsort_r`).
  - `src/stat/stat.c:6` and `src/stat/lstat.c:6`: both are `fstatat(AT_FDCWD, ...)`, differing only
    in the flag. `src/mq/mq_send.c:5` is `mq_timedsend(..., 0)`. `src/temp/mkstemp.c:5` is
    `__mkostemps(template, 0, 0)`. `src/linux/epoll.c:37` is `epoll_pwait(..., 0)`.
  - `src/thread/pthread_mutex_lock.c:9` (`__pthread_mutex_timedlock(m, 0)`),
    `src/thread/pthread_rwlock_rdlock.c:5`, `src/thread/pthread_cond_wait.c:5`,
    `src/thread/sem_wait.c:5`: untimed wait = timed wait with null timeout.
  - `src/thread/cnd_wait.c:5-8` and `src/thread/mtx_lock.c:8-11`: comment saying the null-timeout
    call is an extension used "to avoid duplication of the logic for return values".
  - `src/signal/sigwaitinfo.c:5`, `src/signal/sigwait.c:6`: built on `sigtimedwait(..., 0)`.
    `src/process/wait.c:5`: `waitpid((pid_t)-1, status, 0)`.
  - `src/passwd/getpwent.c:21`, `:28`, `:35`: `getpwent`, `getpwuid`, `getpwnam` all call
    `__getpwent_a`/`__getpw_a`. `src/prng/lrand48.c:7` calls `__rand48_step`.
    `src/time/wcsftime.c:38` reuses `__strftime_fmt_1`. `src/locale/dcngettext.c:270-283`: `dcgettext`,
    `dngettext`, `dgettext` each one line into `dcngettext`.
  - Exception the readers noted: the two-way search is duplicated in `src/string/strstr.c:33`,
    `src/string/memmem.c:37` and `src/string/wcsstr.c:6`, because the end test and element type
    differ.
- **Check:** for each group of related entry points (v-/variadic forms, n-/non-n forms, narrow/wide,
  by-name/by-id, timed/untimed, legacy/modern), find which one holds the logic; the others must only
  adjust arguments (and, at most, take a fast path) and delegate. A violation is two siblings that
  each hold a copy of the parsing, loop, wait or syscall fallback logic.
- **Applies when:** an API has several entry points that differ only in argument shape, limit,
  destination, key type or deadline.
- **Don't apply when:** the general form costs something the narrow one can avoid on a hot path, or
  the variants really need different algorithms (as with the two-way searches above).
- **Strength:** core (verified in C stdio, D syscalls, B threads, F locale; map: core)
- **Basis:** both (stated in `cnd_wait.c` and `mtx_lock.c`; practised elsewhere)
- **Transfer:** any language

### MUSL-API-002: Make the reentrant `_r` function the real implementation and the non-reentrant interface a call to it that passes function-local static storage.

- **Rationale:** the only difference between the two forms is where the result lives, so the legacy
  form contains nothing else and cannot drift from the real one. The static is private to one
  function, so it couples nothing, and thread-safe callers get a function with no hidden state.
- **Evidence:**
  - `src/time/gmtime.c:6-7`, `src/time/localtime.c:5-6`, `src/time/asctime.c:5-6`: a
    `static struct tm`/`static char buf[26]` passed to `__gmtime_r`, `__localtime_r`, `__asctime_r`.
  - `src/prng/drand48.c:14-16`: `drand48` is `erand48(__seed48)`, the explicit-state form over the
    shared seed.
  - `src/network/getservbyname.c:6-11`: static `servent` and buffer passed to `getservbyname_r`.
    `src/network/ether.c:25-29` and `:40-43`: `ether_aton`/`ether_ntoa` over the `_r` forms.
  - `src/crypt/crypt.c:12-13`: a static 128-byte buffer passed to `__crypt_r`;
    `src/crypt/crypt_r.c:5-8` states the structure is used "purely as a char buffer" with no internal
    state.
  - `src/unistd/ttyname.c:7-13`: static `buf[TTY_NAME_MAX]` passed to `ttyname_r`, turning its return
    code into errno. `src/misc/ptsname.c:6-7`: static buffer passed to `__ptsname_r`.
  - `src/multibyte/mbrlen.c:5-6`: a function-local static state passed to `mbrtowc` when the caller
    passes NULL; `src/multibyte/mbrtowc.c:8`, `:14` uses the same NULL-means-internal-state form.
  - Variations: `src/network/gethostbyname2.c:10-23` keeps a static pointer to a heap buffer that
    doubles while the `_r` call returns `ERANGE`; `src/passwd/getspnam.c:7-15` mallocs its static
    line once. Exception: `src/string/strtok.c:5-6` keeps its own copy of the logic instead of calling
    `strtok_r`.
- **Check:** for each reentrant/non-reentrant pair, the non-reentrant function should contain only
  its static storage, a call to the `_r` form, and the translation of the result convention (return
  code to errno or NULL). A violation is a second implementation, or an `_r` function that reads a
  static.
- **Applies when:** a standard requires both a stateful legacy interface and a reentrant one.
- **Don't apply when:** you are designing a new API; then require the caller's storage and offer no
  static form.
- **Strength:** core (verified in F locale/time, G network/crypt, D syscalls, C multibyte; map: core?)
- **Basis:** both (stated in `src/crypt/crypt.c` and `src/crypt/crypt_r.c`)
- **Transfer:** any language

### MUSL-API-003: Report a too-small caller buffer as an error (`ERANGE`, `ENOSPC`, `EAI_OVERFLOW`), never as success with a truncated result, and where the result is built in private storage first, test the full length before the first byte reaches the caller's buffer.

- **Rationale:** callers never take a truncated, unterminated or half-written name for a valid one,
  and the error tells them to retry with more space. Building the whole result first, then copying,
  keeps the caller's buffer untouched on failure.
- **Evidence:**
  - `src/network/inet_ntop.c:11`, `:48-51`, `:57`: formats into local `buf[100]`; `strcpy` only if
    `strlen(buf) < l`, else `errno = ENOSPC`.
  - `src/network/getnameinfo.c:185-186` and `:197-199`: `if (strlen(buf) >= nodelen) return
    EAI_OVERFLOW;` before each `strcpy`.
  - `src/network/gethostbyname2_r.c:47-53`: computes `need` for every part, returns `ERANGE` before
    writing. `src/network/gethostbyaddr_r.c:34`: the same check up front.
  - `src/passwd/getpw_r.c:15-27`: runs the allocating worker, returns `ERANGE` if `size < len`, and
    only then copies and rebases each pointer with `FIX` (`:4`). `src/passwd/getgr_r.c:18-32`: the same
    for groups, with the member array placed before the strings.
  - `src/unistd/getlogin_r.c:9-10`: `if (strlen(logname) >= size) return ERANGE;` before `strcpy`.
  - `src/thread/pthread_getname_np.c:13`: `if (len < 16) return ERANGE;` before any work.
  - Weaker form, error still reported but bytes already written: `src/unistd/ttyname_r.c:15-18`
    (`readlink` into the caller's buffer, `ERANGE` if it filled it), `src/misc/pty.c:31`
    (`snprintf ... >= len` returns `ERANGE`), `src/string/strerror_r.c:8-13` (copies a terminated
    prefix and returns `ERANGE`, as POSIX describes).
  - Not covered: `src/regex/regerror.c:36` follows the different, standard-mandated
    contract of truncating and returning the size needed.
- **Check:** for every function that writes into a caller buffer with a length, find the length test.
  A violation is returning success after truncating (a `strncpy`-style partial copy with no error).
  For a result assembled in local storage or by a worker, a further violation is copying before the
  full-length test.
- **Applies when:** an API fills a caller-sized buffer.
- **Don't apply when:** partial progress is the defined behaviour (`write`, `snprintf`, `regerror`).
- **Strength:** core (verified in G network, F passwd, D unistd, B thread, C string; map: core?).
  The "nothing written before the check" part holds only where the result is built first.
- **Basis:** practised
- **Transfer:** any language

### MUSL-API-004: When the kernel call already matches the POSIX contract, write the wrapper as one line, `return syscall(SYS_x, ...);`, and use raw `__syscall` with no errno conversion for calls that cannot fail.

- **Rationale:** the kernel is the authority on argument validity; a second user-space check can only
  disagree with it or go stale. Calls that cannot fail skip error conversion entirely.
- **Evidence:**
  - `src/unistd/chdir.c:6`, `src/stat/umask.c:6`, `src/mman/mlockall.c:6`, `src/linux/flock.c:6`,
    `src/ipc/msgget.c:8`: each body is `return syscall(SYS_x, args);`.
  - `src/unistd/getpid.c:6`, `src/unistd/getuid.c:6`: `return __syscall(SYS_getpid)` with no errno
    path; `src/unistd/sync.c:6` calls `__syscall(SYS_sync)` and returns nothing.
  - `src/signal/kill.c:6`, `src/sched/sched_get_priority_max.c:6`, `:11`: the same in other areas.
  - `src/time/clock_getres.c:20`, `src/time/timer_getoverrun.c:11`: the same in time, after the
    time64/handle adjustments.
  - Search: 172 source files under `src/` contain a line `return syscall(SYS_...`, `return
    __syscall(SYS_...` or `return syscall_cp(SYS_...`; 141 of the 323 `.c` files in the D folders do.
    (Some of these return the syscall after argument adaptation, not as the only line.)
- **Check:** in a thin wrapper, every line beyond the syscall must map to a known kernel/POSIX
  mismatch (time64, missing syscall fallback, struct translation). A violation is defensive
  re-validation of arguments the kernel already checks, or errno conversion around a call that
  cannot fail.
- **Applies when:** you wrap a lower layer whose semantics already match the contract you expose.
- **Don't apply when:** the lower layer is untrusted or its contract differs; then translate
  explicitly.
- **Strength:** core (verified in D syscalls, B signal/sched, F time; map: local)
- **Basis:** practised
- **Transfer:** any language

### MUSL-API-005: Keep every interface the standard names, and make unsupported options return a fixed error and obsolete database interfaces stubs that return "nothing found", rather than omitting the symbol.

- **Rationale:** portable and old programs still link and get a clean, defined failure, while the
  library carries none of the machinery (databases, global resolver state, scheduling policy) the
  feature would need. The policy sits in one tiny function, not in scattered `#ifdef`s.
- **Evidence:**
  - `src/thread/pthread_attr_setscope.c:8-9`: `PTHREAD_SCOPE_PROCESS` returns `ENOTSUP`.
    `src/thread/pthread_mutexattr_setprotocol.c:23-24`: `PTHREAD_PRIO_PROTECT` returns `ENOTSUP`.
    `src/thread/pthread_mutex_setprioceiling.c:5`: `return EINVAL;`.
  - `src/process/posix_spawnattr_sched.c:8`, `:14`, `:19`, `:24`: all return `ENOSYS`.
    `src/sched/sched_setscheduler.c:7`, `src/sched/sched_getparam.c:7`: `__syscall_ret(-ENOSYS)`.
  - `src/network/ent.c:3-19`, `src/network/serv.c:3-14`, `src/network/netname.c:3-11`: `get*ent`
    and `getnetby*` return 0; `set*`/`end*` are empty. `src/network/ether.c:45-58`: `ether_line`,
    `ether_ntohost`, `ether_hostton` return -1. `src/network/res_init.c:3-6` returns 0.
  - `src/network/res_state.c:3`: comment: the object "exists purely to satisfy broken apps".
  - `src/legacy/utmpx.c:6-36`: the utmpx functions return NULL or do nothing;
    `src/legacy/utmpx.c:38-42`: `utmpxname` sets `errno = ENOTSUP` and returns -1.
- **Check:** for each optional or obsolete standard interface not really implemented, there is a
  stub whose result is one the standard allows (an errno-style code, or "no entry"). A violation is
  a missing symbol, a stub that pretends to apply a setting (silent success), or an abort. Where the
  reason is not obvious, compliant code says why in a comment.
- **Applies when:** implementing a standard with optional parts, or keeping a compatibility surface
  for features you chose not to support.
- **Don't apply when:** callers rely on real data and a "not found" stub would silently give wrong
  answers, or a build-time failure would serve them better.
- **Strength:** core (verified in B thread/process/sched, G network, D legacy; map: core?)
- **Basis:** both (stated in `src/network/res_state.c:3`)
- **Transfer:** any language

### MUSL-API-006: Design synchronisation and attribute objects so all-zero is the valid default, with attribute choices packed as bits of one int that `init` copies straight into the object.

- **Rationale:** zero-initialised static objects work with no init call, `init` cannot fail, and
  `destroy` needs no bookkeeping; it does real work only where another party may still touch the
  object (process-shared waiters, a robust-list slot). Packed attribute bits let the lock paths test
  `type&3` (kind), `&4` (robust), `&8` (priority inheritance), `&128` (process-shared) without
  translation.
- **Evidence:**
  - `include/pthread.h:58-60`: `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_RWLOCK_INITIALIZER`,
    `PTHREAD_COND_INITIALIZER` are all `{{{0}}}`.
  - `src/thread/pthread_mutex_init.c:5-6`: `*m = (pthread_mutex_t){0}; if (a) m->_m_type =
    a->__attr;`, a direct copy of the attribute word.
  - `src/thread/cnd_init.c:5`, `src/thread/pthread_mutexattr_init.c:5`,
    `src/process/posix_spawnattr_init.c:5`: init is a zero compound literal.
  - `src/thread/pthread_rwlock_destroy.c:5`, `src/thread/sem_destroy.c:5`,
    `src/process/posix_spawnattr_destroy.c:5`: `return 0;`. `src/thread/mtx_destroy.c:3-5`: empty.
    `src/thread/cnd_destroy.c:5`: "For private cv this is a no-op".
  - `src/thread/pthread_cond_destroy.c:5-12`, `src/thread/pthread_barrier_destroy.c:5-13`,
    `src/thread/pthread_mutex_destroy.c:5-8`: the only destroys that act, and only in the
    process-shared case (the mutex one says why).
  - `src/thread/pthread_attr_get.c:73`, `:78`, `:84`, `:90`: getters decode bits 8, 128, 4 and 3 of
    `__attr`. `src/thread/pthread_mutexattr_settype.c:6`, `src/thread/pthread_mutexattr_setpshared.c:6-7`:
    setters mask and or. `src/thread/pthread_mutex_unlock.c:8-9`, `src/thread/pthread_mutex_trylock.c:13`,
    `:18`, `:27`: the lock code tests the same bits.
  - `src/thread/pthread_condattr_setpshared.c:6-7`, `src/thread/pthread_condattr_setclock.c:6-7`:
    clock id in the low 31 bits, pshared in bit 31.
- **Check:** a zeroed object must be usable; attribute setters only mask and or into one word, and
  init copies it. Violations: an init that allocates, a destroy that frees in the common case, a
  non-zero sentinel default, or an attribute struct of separate fields that init translates one by
  one.
- **Applies when:** objects may be statically initialised or embedded in other structures, and a
  small fixed set of boolean or enum options configures them.
- **Don't apply when:** the object owns resources (fds, heap) that must be released, or options are
  numerous, open-ended or must be validated against each other at init.
- **Strength:** local (B threads/process, with the initializers in H headers; map: local)
- **Basis:** both (comments in `cnd_destroy.c:5`, `pthread_mutex_destroy.c:5-7`)
- **Transfer:** C-family

### MUSL-API-007: Model a stream as a struct carrying its own `read`/`write`/`seek`/`close` function pointers, and make `write(f, 0, 0)` the flush operation of every backend.

- **Rationale:** every stream type (fd, memory, cookie, string sink) is a different set of pointers
  over the same buffer logic, and flushing needs no fifth operation.
- **Evidence:**
  - `src/internal/stdio_impl.h:24-30`: `close`, `read`, `write` and `seek` pointers inside
    `struct _IO_FILE`.
  - `src/stdio/fflush.c:29`, `src/stdio/__stdio_exit.c:12`, `src/stdio/vfprintf.c:692`,
    `src/stdio/vswprintf.c:56`: flush by zero-length write.
  - `src/stdio/__stdio_write.c:7`: the fd backend writes the pending `wbase..wpos` first.
  - `src/stdio/fmemopen.c:59-63`, `src/stdio/open_memstream.c:40-45`: the memory backends drain the
    pending buffer the same way.
- **Check:** each backend write must first drain `wbase..wpos` and must handle `len == 0`. A
  violation is a backend that ignores pending buffer data, or a separate flush hook.
- **Applies when:** one buffered-I/O layer serves several transports.
- **Don't apply when:** there is a single transport, where the indirection only costs.
- **Strength:** local (C stdio; map: local)
- **Basis:** practised
- **Transfer:** any language

### MUSL-API-008: Validate the whole request in a dry run with a null sink before producing any side effect.

- **Rationale:** a malformed format string or an overflowing positional argument is reported as
  failure with nothing written, instead of partial output followed by an error.
- **Evidence:**
  - `src/stdio/vfprintf.c:675-678`: `printf_core(0, ...)` first, returning -1 on error; the real pass
    is at `:690`.
  - `src/stdio/vfprintf.c:461`, `:531`: `if (f) out(...)` and `if (!f) continue;` make the core
    output-free when the sink is null.
  - `src/stdio/vfwprintf.c:357-366`: the same two passes for wide output.
  - `src/stdio/vasprintf.c:10-14`: size pass with `vsnprintf(0, 0, ...)`, then allocate, then format.
- **Check:** in an operation that both parses and emits, find whether any output can happen before
  parsing is known to succeed. A violation is emitting while parsing when an error can still occur.
- **Applies when:** the input is a small language (format string, template) and partial output is
  harmful.
- **Don't apply when:** the input is a stream that cannot be held or re-read.
- **Strength:** local (C stdio; map: local)
- **Basis:** practised
- **Transfer:** any language

### MUSL-API-009: In a variadic interface, read an optional argument with `va_arg` only when the flags or command say it was passed.

- **Rationale:** reading a vararg the caller did not pass is undefined behaviour and can fault on
  some ABIs. The flag that makes the argument meaningful is also the one that decides whether to read
  it.
- **Evidence:**
  - `src/fcntl/open.c:9-14`, `src/fcntl/openat.c:9-14`: mode read only with `O_CREAT` or `O_TMPFILE`.
  - `src/mq/mq_open.c:11-17`: mode and attr only with `O_CREAT`.
  - `src/mman/mremap.c:22-27`: new address only with `MREMAP_FIXED`.
  - `src/linux/clone.c:38-43`: each trailing pointer only under its `CLONE_*` flag.
  - `src/ipc/semctl.c:21-30`: the `semun` only for commands that take one.
  - `src/thread/sem_open.c:101-107`: mode and value read only after the `O_CREAT` test.
  - Separate, deliberate case: `src/linux/prctl.c:11`, `src/misc/ioctl.c:133`, `src/fcntl/fcntl.c:12`
    always read a fixed-width word that the kernel ignores when unused.
- **Check:** every `va_arg` for an optional argument sits under a condition on the documented flag
  or command. A violation is an unconditional `va_arg` for an argument the caller may omit.
- **Applies when:** writing any C variadic API with optional trailing arguments.
- **Don't apply when:** the language has optional or keyword arguments instead of varargs.
- **Strength:** local (D syscalls, plus `sem_open` in B; two areas; map: local)
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-API-010: Validate arguments to an architecture-dependent operation once in portable C, then call a hidden per-arch primitive that trusts its input.

- **Rationale:** the check is written once for every arch, and the assembly or per-arch C stays
  minimal. Derived operations can then be written generically on top of the primitives, so an arch
  implements only the primitives.
- **Evidence:**
  - `src/fenv/fesetround.c:4`: comment "__fesetround wrapper for arch independent argument check";
    `:10-22` rejects unknown modes (with `#ifdef FE_*` for modes an arch lacks), then
    `return __fesetround(r)`.
  - `src/fenv/x86_64/fenv.s:32-35`: the arch `__fesetround` is `.hidden` and does no check.
    `src/fenv/powerpc64/fenv.c:53-57`: `hidden int __fesetround(int r)` just writes the register.
    `src/fenv/fenv.c:25-27`: the soft-float dummy.
  - Search: 16 of the 25 per-arch fenv files define `__fesetround`; the other 9 are soft-float or
    no-FPU files that include or mirror the generic dummy.
  - `src/linux/clone.c:31-35`: rejects flags that would give an invalid thread/TLS state, then
    `:60` calls `__clone`; `src/thread/x86_64/clone.s:2-3`: `__clone` is `.global`, `.hidden`, and
    does no checking (18 per-arch `clone` files). `src/thread/pthread_create.c:355` and
    `src/process/posix_spawn.c:198` are the other portable callers.
  - Derived operations built only from the primitives (fenv only): `src/fenv/feholdexcept.c:5-7`,
    `src/fenv/feupdateenv.c:5-8`, `src/fenv/fesetexceptflag.c:5-7`.
- **Check:** platform-specific primitives carry no argument validation of their own and are hidden;
  the validation sits in one shared wrapper every platform uses. Composite operations call only the
  primitive layer and contain no platform code. A violation is validation copied into each arch file,
  or a public entry point implemented directly in per-arch code with its own checks.
- **Applies when:** many platform back ends implement the same primitive.
- **Don't apply when:** validity itself depends on the platform in ways a portable wrapper cannot
  express.
- **Strength:** core (verified in E fenv, D linux, B thread/process; map: core?). The "derived
  operations" half is seen in fenv only.
- **Basis:** both (stated in `src/fenv/fesetround.c:4` and `src/linux/clone.c:31`)
- **Transfer:** any language

### MUSL-API-011: Have argument-reduction kernels return the quadrant as an int and the reduced value as a head+tail pair through an out-array, and state the precondition the caller must meet.

- **Rationale:** the tail carries the bits lost in reduction into the polynomial kernel; putting
  preconditions on callers keeps the kernels branch-free.
- **Evidence:**
  - `src/math/__rem_pio2.c:14-17`: "return the remainder of x rem pi/2 in y[0]+y[1]"; `:48`: "caller
    must handle the case when reduction is not needed".
  - `src/math/__sin.c:13-22`: "Input y is the tail of x", "Callers must return sin(-0) = -0 without
    calling here".
  - `src/math/sin.c:70-77`: `n = __rem_pio2(x, y)`, then dispatch on `n&3` passing `y[0], y[1]`.
  - `src/math/__rem_pio2l.c:71`, `src/math/__sinl.c:67`: the same contract for long double.
  - Variation: `src/math/__rem_pio2f.c:43` returns the float reduction in a single `double`, whose
    extra precision does the tail's job.
- **Check:** kernels that lose precision return a correction term (or a wider type), and each
  kernel's comment states the input range and the cases its callers must handle.
- **Applies when:** a fast inner routine needs inputs reduced by an outer routine.
- **Don't apply when:** the routine is public; public functions handle every input themselves.
- **Strength:** local (E math; map: local)
- **Basis:** both
- **Transfer:** any language

### MUSL-API-012: Give each `_l` function a real `locale_t` parameter and make one of the pair a one-line call to the other; where the body reads locale data, the plain function passes the thread's current locale to the `_l` worker.

- **Rationale:** the interface stays standard and ready for richer locales while the minimal locale
  model keeps bodies trivial, and the pair cannot hold two copies of the logic.
- **Evidence:**
  - `src/time/strftime.c:282-285`, `src/time/wcsftime.c:66-69`: `strftime`/`wcsftime` pass
    `CURRENT_LOCALE` to `__strftime_l`/`__wcsftime_l`.
  - `src/errno/strerror.c:42-45`: `strerror` is `__strerror_l(e, CURRENT_LOCALE)`.
  - `src/locale/strcoll.c:5-13`, `src/locale/wcscoll.c:5-14`: the `_l` form takes `loc` (unused:
    collation is by code point, `src/locale/strxfrm.c:5`) and the plain form passes `CURRENT_LOCALE`.
    `src/locale/strxfrm.c:15`, `src/locale/wcsxfrm.c:20`, `src/locale/langinfo.c:69`,
    `src/locale/strfmon.c:97` do the same.
  - The other direction, where the locale can never matter: `src/ctype/isalpha.c:9-12`
    (`__isalpha_l` returns `isalpha(c)`; 14 ctype files have such an `_l` wrapper) and
    `src/locale/strtod_l.c:10-13` (`strtod_l` returns `strtod(s, p)`).
- **Check:** for each `_l`/plain pair, one is a single call to the other. A violation is two
  independent bodies, or a plain function that reads locale data without going through the `_l`
  form.
- **Applies when:** a standard defines locale-parameterised variants.
- **Don't apply when:** none.
- **Strength:** local (F locale/time and A errno; the C ctype files go the other way; map: local).
  The plain function does not always call the `_l` form: ctype and `strtod_l` run the other way.
- **Basis:** both (comment `src/locale/strxfrm.c:5`)
- **Transfer:** any language

### MUSL-API-013: Encode small handle state directly in the opaque handle value, with a tag bit, and allocate only for the cases that need mutable state.

- **Rationale:** the common case cannot fail on allocation and needs no freeing; the tag tells the
  use and close functions which representation they hold.
- **Evidence:**
  - `src/locale/iconv.c:125-128`: `combine_to_from` returns `f<<16 | t<<1 | 1`.
  - `src/locale/iconv.c:153-163`: allocates only for stateful charsets (UTF-16, UTF-32, UCS2,
    ISO-2022-JP).
  - `src/locale/iconv.c:231-234` and `src/locale/iconv_close.c:6`: the low bit selects the
    representation before any dereference or `free`.
  - `src/time/timer_create.c:144`: a thread-based timer's `timer_t` is `INTPTR_MIN | td>>1`.
    `src/time/timer_delete.c:7-8`, `src/time/timer_getoverrun.c:7-9`: a negative handle is decoded
    back to the thread pointer.
- **Check:** every function taking the handle tests the tag before dereferencing. A violation is one
  site that dereferences or frees the handle without the tag check.
- **Applies when:** a handle usually carries a few bits of immutable information.
- **Don't apply when:** handles must be validated against forgery or reuse.
- **Strength:** local (F locale/time; map: local)
- **Basis:** practised
- **Transfer:** C-family

### MUSL-API-014: Pass throwaway out-parameters and small argument arrays as compound literals instead of named locals.

- **Rationale:** the value lives exactly as long as the call, and the call site shows its shape;
  this is how musl builds the `{seconds, nanoseconds}` arrays for time64 and legacy syscalls without a
  named temporary per call.
- **Evidence:**
  - `src/locale/dcngettext.c:51`: `&(size_t){0}` for an ignored length.
  - `src/passwd/getpw_a.c:65`: `(int[]){0}` for an ignored swap flag.
  - `src/time/clock_nanosleep.c:17`, `src/time/clock_settime.c:15`: `((long long[]){s, ns})`.
  - `src/prng/srand48.c:5`: `(unsigned short [3]){ 0x330e, seed, seed>>16 }`.
  - `src/time/utime.c:8-10`: a `(struct timespec [2]){...}` built inline.
  - `src/thread/pthread_mutex_timedlock.c:51`: `__timedwait(&(int){0}, ...)`.
  - `src/select/select.c:43`: `((syscall_arg_t[]){ 0, _NSIG/8 })`.
  - `src/network/res_msend.c:49`: `&(int){1}` for a socket option.
  - `src/stdio/fgetln.c:15`: `(size_t[]){0}` for `getline`'s size.
  - `src/linux/statx.c:22`: `*stx = (struct statx){0};` (the zeroing use).
  - Search: 40 array or scalar compound literals passed as arguments across 13 `src/` folders
    (thread, time, select, network, signal, locale, ipc, mq, stat, linux, passwd, process, stdio).
- **Check:** look for single-use locals whose only purpose is to be passed by address or as a small
  array. A violation is a named temporary declared, filled and passed once.
- **Applies when:** C99 or later.
- **Don't apply when:** the callee keeps the pointer beyond the call.
- **Strength:** core (verified in F locale/time/passwd/prng, B thread/signal, D select/linux, G
  network, C stdio; map: core?)
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-API-015: Have internal lookup routines fill a caller-supplied array of fixed, named size and return either the number of results or a negative public error code.

- **Rationale:** one `int` carries both outcomes, the caller owns all storage (no allocation inside
  the lookup), and the `[static N]` parameter tells reader and compiler the buffer contract.
- **Evidence:**
  - `src/network/lookup.h:46-48`: `struct service buf[static MAXSERVS]`, `struct address
    buf[static MAXADDRS]`, `char canon[static 256]`; `:43-44` define `MAXADDRS 48`, `MAXSERVS 2`.
  - `src/network/lookup_name.c:308`, `:336`: returns `cnt`, or `EAI_NONAME` when none.
    `include/netdb.h:44`: `EAI_NONAME` is `-2`.
  - `src/network/lookup_serv.c:12`, `:113`: `return cnt > 0 ? cnt : EAI_SERVICE;`.
  - `src/network/getaddrinfo.c:91-95`: the caller tests `< 0` and passes the code straight up.
- **Check:** internal producers of a bounded number of results take an output array whose capacity is
  a named constant in the prototype, and return count-or-negative-error. A violation is a helper that
  mallocs its own result list, or returns 0 for both "none" and "error" with the reason in a global.
- **Applies when:** the result count has a small known upper bound.
- **Don't apply when:** results are unbounded or large; use a growable or streaming interface.
- **Strength:** local (G network; map: local)
- **Basis:** practised
- **Transfer:** C-family

### MUSL-API-016: Leave parameter names out of every prototype in a public header; inline bodies there use reserved `__` names.

- **Rationale:** a parameter name in a prototype is still an identifier a user macro can replace;
  `int open(const char *path...)` breaks if the program has `#define path ...`. Unnamed parameters
  give macros nothing to collide with.
- **Evidence:**
  - `include/stdio.h:70`: `FILE *fopen(const char *__restrict, const char *__restrict);`.
  - `include/sys/stat.h:80`: `int stat(const char *__restrict, struct stat *__restrict);`.
  - `include/arpa/inet.h:19`: `int inet_pton (int, const char *__restrict, void *__restrict);`.
  - `include/endian.h:24`: `static __inline uint32_t __bswap32(uint32_t __x)`: named only in an
    inline body, with a reserved name.
  - Search: a regex for a non-reserved parameter name after a scalar, `struct` or `_t` type in
    `include/` found no real hits (only `__REDIR` lines and unnamed `struct in_addr` parameters)
    across about 1,570 single-line prototypes.
- **Check:** grep the public headers for a prototype parameter with a name that lacks a reserved
  prefix. Each one is a violation.
- **Applies when:** the headers are included by code you don't control, especially system or library
  headers.
- **Don't apply when:** the header is internal and the names are its only documentation.
- **Strength:** local (H headers only; map: local)
- **Basis:** practised
- **Transfer:** C-family

### MUSL-API-017: Expose per-thread or runtime-varying values (`errno`, `MB_CUR_MAX`, `SIGRTMIN`, `h_errno`) as a macro over an accessor function, never as an exported variable.

- **Rationale:** callers keep the standard spelling while the library keeps freedom over storage
  (thread-local, locale-dependent, decided at run time); the location is never part of the ABI.
- **Evidence:**
  - `include/errno.h:15-16`: `int *__errno_location(void);` and `#define errno
    (*__errno_location())`.
  - `include/stdlib.h:81-82`: `#define MB_CUR_MAX (__ctype_get_mb_cur_max())`.
  - `include/signal.h:207-211`: `SIGRTMIN`/`SIGRTMAX` through `__libc_current_sigrtmin()`/`max()`.
  - `include/netdb.h:123`: `#define h_errno (*__h_errno_location())`.
  - Counterpoint: `dynamic.list` lists the few data objects that stay exported (`environ`,
    `stdin`/`stdout`/`stderr`, `timezone`, `optarg`...), because the standards require them to be
    objects.
- **Check:** look for a public `extern` variable whose value depends on thread, locale or runtime
  configuration; each is a violation unless a standard requires an object.
- **Applies when:** a value callers read may later need to become per-thread or computed.
- **Don't apply when:** the standard requires an addressable object, or the value is a process-wide
  constant.
- **Strength:** local (H headers; map: local)
- **Basis:** practised
- **Transfer:** any language

### MUSL-API-018: When a type's ABI must change, redirect the public name in the header to a new symbol with an asm label behind one per-arch switch, and keep the old symbol for old binaries.

- **Rationale:** new compiles bind to `__stat_time64` while existing binaries keep using `stat`, with
  no ELF symbol versioning; the redirect is visible in the header and is on only for the 32-bit archs
  whose `time_t` changed.
- **Evidence:**
  - `include/features.h:38`: `#define __REDIR(x,y) __typeof__(x) x __asm__(#y)`.
  - `arch/i386/bits/alltypes.h.in:1`: `#define _REDIR_TIME64 1`. Search: set in 9 archs (arm, i386,
    m68k, microblaze, mips, mipsn32, or1k, powerpc, sh), none of them 64-bit.
  - `include/sys/stat.h:193-200`: `__REDIR(stat, __stat_time64);` and five more under
    `#if _REDIR_TIME64`.
  - `include/pthread.h:231-239`: the timed lock and wait functions, `pthread_timedjoin_np` under the
    same `_GNU_SOURCE` gate as its declaration.
  - `include/signal.h:292-298`: `sigtimedwait` redirected under its declaration's feature gate.
  - `compat/time32/time32.h:75`: `int __stat_time32() __asm__("stat");`: the old symbol is kept as a
    32-bit-time shim; `arch/i386/arch.mak:1` adds `compat/time32` to the build for such archs.
  - Search: 63 `__REDIR(` lines in 21 public headers.
- **Check:** when a public struct or typedef changes size, each function taking it is redirected to a
  new symbol rather than changed in place, the redirect sits under the declaration's feature gate, and
  a shim keeps the old symbol.
- **Applies when:** a shared library must keep old binaries working while new builds pick up a
  changed type.
- **Don't apply when:** the library is static-only or makes no binary-compatibility promise.
- **Strength:** local (H headers/build; map: local)
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-API-019: Declare every internal function and object `hidden` so it binds at link time, and leave dynamically exported only the public API plus the data objects the standards force to be interposable.

- **Rationale:** in `libc.so`, default-visibility references cost a GOT load or PLT call, need
  startup relocations and block optimisation, and let applications accidentally replace internal
  calls. Public data must stay interposable for copy relocations. Hidden `const` accessors (errno,
  thread pointer) can also be hoisted.
- **Evidence:**
  - `src/include/features.h:7`: `#define hidden __attribute__((__visibility__("hidden")))`.
  - `src/internal/libc.h:37`: `extern hidden struct __libc __libc;`.
  - `src/include/stdio.h:12-18`: even the public `stdin`/`stdout`/`stderr` macros are redirected to
    hidden `__stdin_FILE` objects inside libc.
  - `src/include/errno.h:6-9`: the internal errno accessor is `const` and `hidden`.
  - `ldso/dynlink.c:1768-1772`: stage 2b exists "so that loads of the thread pointer and &errno can
    be pure/const and thereby hoistable".
  - `arch/x86_64/reloc.h:17-20`: `GETFUNCSYM` uses `.hidden` and a RIP-relative `lea`.
  - `src/thread/x86_64/syscall_cp.s:3`, `src/signal/x86_64/restore.s:3`: `.hidden` in assembly too.
  - `src/malloc/oldmalloc/malloc_impl.h:37`, `src/time/time_impl.h:3-7`,
    `src/network/lookup.h:46-48`: area-private helpers are `hidden`.
  - `configure:610-615`: comment: public data must be interposable for copy relocations, everything
    else bound at link time; `--dynamic-list` chosen over `-Bsymbolic-functions` "for greater
    control". `dynamic.list`: the whole list is `environ`, stdio streams, the malloc family,
    `timezone`/`daylight`/`tzname`, `signgam`, `optarg` and friends, `getdate_err`, `h_errno`,
    `program_invocation_name`, `__stack_chk_guard`.
  - Search: `hidden` appears in source files of 24 `src/` folders plus `ldso/`.
- **Check:** in a shared library, every non-API global and helper is hidden, and the set of
  interposable symbols is stated explicitly rather than left to the toolchain default. A violation is
  an internal symbol in the dynamic symbol table, or a function interposable without a stated reason.
- **Applies when:** building shared libraries on ELF-like platforms.
- **Don't apply when:** interposing a symbol is a supported feature (musl keeps the malloc family on
  the list for that reason), or the symbol is used across DSOs.
- **Strength:** core (verified in A internals/ldso, B thread/signal, D malloc, F time, G network, H
  build; map: core)
- **Basis:** both (stated in `configure:610-615` and `ldso/dynlink.c:1768-1772`)
- **Transfer:** C-family

## ERR: Error handling

### MUSL-ERR-001: Inside the library, carry kernel results as raw negative errno values (`__syscall`) and convert them to `-1`/errno exactly once, at the public return, through `__syscall_ret`; report user-space precondition failures the same way, as `return __syscall_ret(-EXXX);`.

- **Rationale:** a raw value can be tested (`r == -ENOSYS`, `-EINTR`), retried or used for a fallback without touching thread-local errno or clobbering the caller's. With one conversion point (`r > -4096UL`), errno changes only on a real, final failure. Emulations that replace a missing syscall return the same raw form, so they drop into the same macros. A precondition check that goes through `__syscall_ret(-E…)` leaves by the same path as a kernel error, so every wrapper has one error convention.
- **Evidence:**
  - `src/internal/syscall_ret.c:4-11`: the only conversion, `if (r > -4096UL) { errno = -r; return -1; }`.
  - `src/internal/syscall.h:44-45`, `:58-59`: `syscall(...)` is `__syscall_ret(__syscall(...))`, and the same for the `_cp` pair.
  - `src/internal/emulate_wait4.c:23-26`, `src/internal/syscall.h:409-411`: the wait4 emulation returns the raw negative result and is dropped in as `__sys_wait4`.
  - `src/exit/_Exit.c:6-7`, `src/env/__init_tls.c:22`: raw `__syscall` where errno must not be touched.
  - `src/unistd/close.c:16-18`: raw result fixed up (`-EINTR` becomes 0), then converted once.
  - `src/unistd/dup2.c:10-19`, `src/linux/epoll.c:14-18`, `src/stat/fstatat.c:143-151`: retry or fallback decided on raw codes, one `__syscall_ret` at the end.
  - `src/time/clock_gettime.c:66-97`: vdso, 64-bit and 32-bit attempts chained on raw values; every exit converts with `__syscall_ret`.
  - Preconditions: `src/unistd/dup3.c:11`, `src/stat/fstat.c:9`, `src/select/select.c:17`, `src/ipc/semget.c:13`, `src/dirent/posix_getdents.c:8`, `src/network/setsockopt.c:23`, `:27`, `src/signal/setitimer.c:12-13`, `src/sched/sched_getparam.c:7` (`-ENOSYS` for an unimplemented call).
  - Search: `rg '__syscall_ret\(-E' src` gives 39 lines in 11 folders (unistd, stat, linux, sched, network, time, ipc, signal, select, fcntl, dirent). `__syscall(` appears 276 times in `src/` and `ldso/`.
- **Check:** in a function that makes more than one kernel call, intermediate results should stay raw negative codes, with one `__syscall_ret` (or `syscall()`) at each public return. Violations: an internal helper that sets errno and returns -1 to other internal code; setting errno and then making another call that may clobber it or succeed; testing `errno` after a raw call. Direct `errno = E…; return …;` is acceptable only where the return type cannot carry the code (`src/mman/mmap.c:17-24` returns `MAP_FAILED`) or the function never makes a raw syscall (`src/termios/tcsetattr.c:7-10` delegates to `ioctl`).
- **Applies when:** a layer sits between an interface that signals errors in-band (negative codes, result values) and callers that expect a global or thread-local error indicator.
- **Don't apply when:** the lower layer already reports errors the way your API does, or the language carries errors in exceptions or result types end to end.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### MUSL-ERR-002: Follow each API family's specified error convention exactly, and translate every lower-level error into that interface's documented error set at the boundary.

- **Rationale:** POSIX and C give different families different conventions: pthread, C11 thread, `posix_*` and spawn functions return the error number and must not change errno; classic functions return -1 and set errno; resolver functions use `h_errno` or EAI codes. Callers code against the specified list, so kernel-specific or misleading codes (`ENOENT` from a `/proc` fallback) must not leak. One raw kernel result adapts to either family with one idiom: `-__syscall(...)` for error-returning functions, `__syscall_ret(...)` for errno functions.
- **Evidence:**
  - `src/sched/affinity.c:14` versus `:27`: the same syscall, returned as `-__syscall` for `pthread_setaffinity_np` and through `__syscall_ret` for `sched_getaffinity`.
  - `src/thread/pthread_kill.c:13`, `src/thread/pthread_setschedparam.c:10`, `src/thread/pthread_sigmask.c:9`: `-__syscall(...)` returned as the error number.
  - `src/fcntl/posix_fallocate.c:6`, `src/fcntl/posix_fadvise.c:10`, `:13`, `src/mman/posix_madvise.c:7-8` (also makes `MADV_DONTNEED` a no-op), `src/malloc/posix_memalign.c:6-8` (`return EINVAL;`, `return errno;`).
  - `src/signal/sigprocmask.c:6-9`: the classic wrapper over `pthread_sigmask` turns the code into `errno = r; return -1`.
  - `src/process/posix_spawn.c:194`, `:218`: errno captured into `ec` and returned as the value.
  - `src/thread/pthread_create.c:357-362`: comment "All clone failures translate to EAGAIN", then `ret = -EAGAIN`.
  - `src/aio/aio.c:292-293` (`if (errno != EBADF) errno = EAGAIN;`), `src/aio/lio_listio.c:101-104`.
  - `src/process/fexecve.c:14`: `ENOENT` from the `/proc/self/fd` path becomes `EBADF`. `src/process/execvp.c:40-51`: `EACCES` remembered and reported only if no later path succeeds.
  - `src/thread/thrd_create.c:7-11`, `src/thread/mtx_timedlock.c:8-12`, `src/thread/cnd_timedwait.c:8-13`: C11 wrappers map pthread codes onto `thrd_*` with an exhaustive `switch` and `default: thrd_error`; `src/thread/tss_create.c:6-9` comments why it cannot be a tail call.
  - `src/network/gethostbyname2_r.c:22-39`, `src/network/gethostbyaddr_r.c:50-65`: internal EAI codes mapped in one switch to `h_errno` values plus an errno return, with `default:` grouped with `EAI_FAIL`. `src/network/getservbyname_r.c:38-44`, `src/network/getservbyport_r.c:44-55`: EAI codes to `ENOMEM`/`ERANGE`, `default: return ENOENT`.
  - `src/passwd/getpw_a.c:26`, `:43`, `src/passwd/getpw_r.c:16-19`, `src/passwd/getgr_r.c:19-22`: lookups set `*res = 0` first, treat `ENOENT`/`ENOTDIR` on the database as "not found" (return 0, null result) and report a too-small caller buffer as `ERANGE`.
  - Search: no `errno =` assignment in any `src/thread/pthread_*.c`, `mtx_*.c`, `cnd_*.c` or `thrd_*.c` (one file, `pthread_getattr_np.c:19`, only reads errno).
- **Check:** for each public function, identify its specified family and error list. Error-returning functions must not assign errno on any path and must not use `__syscall_ret`/`syscall()` (which give -1 and set errno). errno functions must return -1 and set it. Where one internal vocabulary serves several public families, the conversion is a single switch at the boundary with an explicit `default` sent to the most conservative public error. Violations: a pthread or `posix_*` function that sets errno; a classic function that returns a positive code; a raw kernel code outside the specified list passed through.
- **Applies when:** implementing or wrapping interfaces with a specified error set, especially several conventions under one roof.
- **Don't apply when:** the codebase defines one error convention of its own, or the interface is documented to pass lower-layer errors through.
- **Strength:** core
- **Basis:** both (stated at `src/thread/pthread_create.c:357`, `src/thread/tss_create.c:6-8`)
- **Transfer:** any language

### MUSL-ERR-003: Save errno before internal work and restore it whenever the operation must not visibly change it: signal handlers, `free`/`realloc` internals, and paths that succeed or report "not found" after an internal call failed.

- **Rationale:** callers routinely free buffers or print between a failing call and reading its errno, and a signal can interrupt code that is about to read errno. A handler, an allocator `munmap`, or a missing translation file that leaves errno changed corrupts the caller's error reporting. A function specified not to touch errno, or one that succeeds, must leave it as it found it.
- **Evidence:**
  - `src/thread/synccall.c:24`, `:41`: the SIGSYNCCALL handler saves and restores errno.
  - `src/signal/psignal.c:13-22`: comment that psignal "is not permitted" to change errno, restored on success.
  - `src/process/fork.c:65`, `:88`: errno saved after `_Fork`, restored after the atfork handlers if the fork failed.
  - `src/malloc/mallocng/free.c:123-125` (around madvise), `:147-149` (around munmap); `src/malloc/oldmalloc/malloc.c:484-491` (madvise), `:504-506` (munmap).
  - `src/locale/dcngettext.c:133`, `:153`, `:266`: errno saved on entry, restored on the "no translation" and success returns.
  - `src/passwd/getspnam_r.c:70`, `:123`, `src/passwd/getspnam.c:11`, `:16`: errno set to the error if any, else restored.
  - `src/passwd/nscd_query.c:35`, `:47`, `:62-67`: comment "The value of errno must be left unchanged in this case" when no nscd is running.
  - Search: save/restore pairs (`old_errno`, `errno_save`, `int e = errno`, `orig_errno`) appear in malloc, locale, passwd, dirent, misc, process, regex, signal, stdio and thread.
- **Check:** every library-installed signal handler, every free/destroy routine, and every function that can succeed after an internal failed call brackets the inner work with `int e = errno; … errno = e;` (or restores on the success path). Violations: a handler that calls something able to set errno without restoring it; an unbracketed `munmap`, `madvise`, `close` or `unlink` inside a free routine; a successful lookup that leaves `ENOENT` in errno.
- **Applies when:** the API reports errors through global or thread-local state that callers read later.
- **Don't apply when:** errors are returned by value or by exception only.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### MUSL-ERR-004: Do every fallible step before the point of no return, reserving resources in advance, and publish the change last, so a failure leaves the shared structure exactly as it was.

- **Rationale:** some effects cannot be undone once visible: a created file, a started thread, thread exit, a node linked into a shared list. Reserving first (a table slot, an allocation, explicit scheduling before the thread is published) means a later failure cannot strand state, and callers can keep using the old state after an out-of-memory error. Where a multi-step operation cannot be ordered this way, the dynamic linker snapshots the global state and rolls back to it on failure.
- **Evidence:**
  - `src/thread/sem_open.c:55-70`: comment "Reserve a slot ... there is no way to handle failures after creation of the file", then the slot is reserved with a dummy pointer.
  - `src/thread/pthread_create.c:357-360`: explicit scheduling is attempted "before unlocking the thread list so that the failed thread is never exposed".
  - `src/thread/pthread_create.c:97-108`: the last-thread check happens first, then "At this point we are committed to thread termination."
  - `src/aio/lio_listio.c:79-87`: the state block is allocated before any request is submitted.
  - `src/search/hsearch.c:10`: stated, "after resize fails with ENOMEM the state of tab is still usable"; `:51-55` restores the old table; `:141-146` undoes the insert when the resize fails.
  - `src/locale/dcngettext.c:69-74`, `src/locale/locale_map.c:80-84`, `src/locale/dcngettext.c:206-210`: allocate the node before linking it; on failure unlock or unmap and stop.
  - `ldso/dynlink.c:2123-2131` snapshots TLS, symbol and DSO list tails; `:2133-2162` on failure frees every DSO added past the snapshot and restores each saved value.
- **Check:** find the irreversible or published step in each multi-step operation. Everything after it must be infallible, or its failure must be harmless; after each allocation failure path, every earlier mutation must be undone or not yet made. Violations: linking a node, then failing to fill it; an allocation or syscall that can fail after the side effect is visible.
- **Applies when:** an operation modifies long-lived shared state or has an externally visible commit.
- **Don't apply when:** every step is cheaply reversible, or the process aborts on failure anyway.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-ERR-005: In the dynamic linker, send every error through one reporter whose behaviour depends on the phase: before run time, print and remember the failure so startup can report everything and exit 127; at run time, set `dlerror` and `longjmp` to the transaction's rollback.

- **Rationale:** at startup the useful behaviour is to report every missing symbol or library and then exit; under `dlopen` it is to leave the process exactly as it was. One `error` function pointer plus the `if (runtime) longjmp(*rtld_fail, 1);` idiom gives both without duplicating relocation and loading code.
- **Evidence:**
  - `ldso/dynlink.c:40-42`: `error` starts as `error_noop`; `:1827` switches it to `error_impl` ("Activate error handler function").
  - `ldso/dynlink.c:2422-2435`: `error_impl` prints and sets `ldso_fail` before run time, else calls `__dl_vseterr`.
  - `ldso/dynlink.c:442-445`, `:1275-1276`, `:1285-1288`, `:1333-1335`, `:1427-1429`: `error(...); if (runtime) longjmp(*rtld_fail, 1);` then `continue`.
  - `ldso/dynlink.c:2046`: `if (ldso_fail) _exit(127);` once all startup errors are reported.
  - Search: `longjmp(*rtld_fail` occurs 12 times in `ldso/dynlink.c`.
- **Check:** in code that runs both in a "must succeed or abort" phase and a "may fail, caller continues" phase, the error policy is chosen in one place. Violations: `exit` or `abort` calls deep in shared code; a run-time failure that returns without unwinding to the rollback point.
- **Applies when:** the same code runs in a startup phase and a recoverable run-time phase.
- **Don't apply when:** operations are naturally atomic or there is only one phase.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-ERR-006: Record stream failure as sticky `F_ERR`/`F_EOF` bits, zero the write pointers on a write error so callers detect it by testing `!f->wpos`, and inside a formatting call stop emitting once in error and restore the caller's earlier error bit at the end.

- **Rationale:** errors survive until `clearerr` as the standard requires, and a failed flush leaves the FILE refusing further buffered writes. Clearing `F_ERR` for the call, then OR-ing the old bit back, lets the call detect its own failure without losing an error the caller already had, and no output follows a failed write.
- **Evidence:**
  - `src/stdio/__stdio_write.c:26-29`, `src/stdio/fopencookie.c:65-68`, `src/stdio/vswprintf.c:28-31`: on failure, `wpos = wbase = wend = 0` and `F_ERR` set.
  - `src/stdio/__stdio_read.c:14-16`: `cnt ? F_ERR : F_EOF`.
  - `src/stdio/fflush.c:28-33`, `src/stdio/fseek.c:16-18`: callers test `!f->wpos` after a flush.
  - `src/stdio/__toread.c:8-11`, `src/stdio/__towrite.c:6-9`: wrong-direction use sets `F_ERR`.
  - `src/stdio/vfprintf.c:135` (`out` does nothing once `ferror`), `:533-534` ("Do not process any new directives once in error state"), `:681-682`, `:698-699` (save `olderr`, clear, OR back).
  - `src/stdio/vfwprintf.c:128`, `:133`, `:364-368`: the same in the wide version.
- **Check:** each backend failure path sets the flag and clears `wpos/wbase/wend`; each flush caller tests the pointer afterwards; each multi-step output routine guards on prior failure and restores pre-existing flags. Violations: a short write without `F_ERR`; a caller assuming a flush succeeded; clearing the caller's error bit permanently.
- **Applies when:** a buffered object whose errors must be observable later, apart from the call that failed.
- **Don't apply when:** each call reports its own outcome and there is no persistent status.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-ERR-007: Correct a kernel result that departs from POSIX (or a known kernel or vdso bug) in the wrapper itself, in a line or two next to the call, with a comment when the reason is not obvious.

- **Rationale:** the library, not the application, is responsible for conformance. Fixing the value at the boundary keeps every caller portable and puts the workaround where a reader of the call will see it.
- **Evidence:**
  - `src/mman/mmap.c:33-35`: comment "Fixup incorrect EPERM from kernel", turned into `ENOMEM`.
  - `src/mq/mq_unlink.c:11`: `EPERM` becomes `EACCES`.
  - `src/unistd/close.c:17`: `EINTR` from close becomes success.
  - `src/misc/pty.c:11`: `ENOSPC` becomes `EAGAIN`. `src/unistd/nice.c:17-18`: `EACCES` becomes `EPERM`.
  - `src/dirent/readdir.c:17`: `ENOENT` from a deleted directory is end of stream.
  - `src/misc/getpriority.c:7-8`: kernel 1..40 range converted to the POSIX nice value.
  - `src/thread/__timedwait.c:54-58`: comment "Mitigate bug in old kernels wrongly reporting EINTR", then `EINTR` dropped unless interrupting handlers exist.
  - `src/time/clock_gettime.c:69-75`: comment on "buggy vdso implementations [that] return ENOSYS"; only `EINVAL` is trusted, other vdso errors fall through to the syscall.
- **Check:** where the kernel's errno or result for a case differs from the standard's, the translation is at the wrapper, adjacent to the call. Violations: passing the kernel value through, or fixing it in callers.
- **Applies when:** implementing a standard on a substrate that does not quite conform to it.
- **Don't apply when:** the interface deliberately exposes the substrate's own semantics.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-ERR-008: When an operation must be applied to every thread and fails on one after succeeding on another, kill the process with SIGKILL instead of returning with inconsistent state.

- **Rationale:** threads left with different credentials or group lists are a security hole the caller cannot detect or repair. An uncatchable kill is the only safe outcome. The shared result starts nonzero so that failure on the first thread is reported normally rather than killing.
- **Evidence:**
  - `src/unistd/setxid.c:16-23`: comment "forcibly killing the process is the only safe thing to do ... Use SIGKILL because it is uncatchable"; `:29-31` initial `.ret = 1` with its comment.
  - `src/linux/setgroups.c:18-25`, `:31-33`: the same in setgroups.
- **Check:** in any "apply to all threads or replicas" routine, look at partial failure. Violation: returning an error after some participants have already committed.
- **Applies when:** a security-relevant state change must hold across all workers and cannot be rolled back.
- **Don't apply when:** the change can be rolled back, or partial application is harmless.
- **Strength:** local
- **Basis:** stated
- **Transfer:** any language

### MUSL-ERR-009: Carry a forked or cloned child's setup failure back to the parent as an errno value written to an `O_CLOEXEC` pipe; for children that go on to exec, success closes the pipe with nothing written.

- **Rationale:** the parent learns the exact errno of the child's failure, and for exec-based children tells success (EOF at exec) from failure (data) without polling or races.
- **Evidence:**
  - `src/misc/forkpty.c:21` (`pipe2(p, O_CLOEXEC)`), `:31` (child writes errno), `:41-45` (parent reads it into errno).
  - `src/process/posix_spawn.c:192` (pipe with `O_CLOEXEC`), `:155-163` (child writes the error only if exec failed; comment that the write is atomic), `:204` (no data read means success).
  - `src/unistd/faccessat.c:45` (pipe with `O_CLOEXEC`), `:22` (the cloned checker always writes its result, as it does not exec), `:53-54` (missing data becomes `-EBUSY`).
- **Check:** in code that spawns a child to do setup, look at how failure reaches the parent. Violations: reporting only through exit status (losing errno), or a pipe without close-on-exec.
- **Applies when:** building process-spawning code that needs precise child-side error reporting.
- **Don't apply when:** a spawn API already reports pre-exec errors (posix_spawn itself, a higher-level runtime).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-ERR-010: Treat a missing configuration or system file as empty and fall back to a safe built-in default, naming the "absent" errnos explicitly and still failing on any other open error.

- **Rationale:** a system without `/etc/hosts`, `/etc/resolv.conf`, a locale file, a zone file or nscd is normal, and a bad `LANG` or `TZ` must not make basic calls fail; the program keeps predictable C, UTC or default-path behaviour. A real I/O fault (EMFILE, EIO) must not be mistaken for "no entry".
- **Evidence:**
  - `src/network/lookup_name.c:56-63`: `ENOENT`, `ENOTDIR`, `EACCES` on `/etc/hosts` return 0; anything else `EAI_SYSTEM`.
  - `src/network/lookup_serv.c:74-81`: the same three errnos give `EAI_SERVICE`, others `EAI_SYSTEM`.
  - `src/network/resolvconf.c:22-29`, `:85-89`: the same errnos jump to defaults (nameserver 127.0.0.1); others return -1.
  - `ldso/dynlink.c:1145-1160`: a missing `/etc/ld-musl-$ARCH.path` (`ENOENT`) gives the built-in `/lib:/usr/local/lib:/usr/lib`; any other open error, or a read failure, gives an empty path.
  - `src/locale/locale_map.c:51-52`: an overlong or path-like locale name becomes `C.UTF-8`; `:95-106`: with no locale file, the name is still recorded over the C.UTF-8 map (comment explains why).
  - `src/time/__tz.c:148`, `:188`, `:190-194`: an overlong, unfound or non-TZif zone becomes UTC.
  - `src/passwd/nscd_query.c:61-69`: no running nscd simulates "not found" (comment).
  - `src/passwd/getspnam_r.c:97-103`: `ENOENT`/`ENOTDIR` on the shadow file means not found; other errors are returned.
  - `src/locale/dcngettext.c:151-154`: with no catalogue, the msgid is returned.
- **Check:** for each optional configuration source, the open-failure branch names the "absent" errnos and leads to a defined default, while other errors are reported. Violations: `if (!f) return default;` that hides EMFILE or EIO, or `if (!f) return error;` that breaks minimal systems.
- **Applies when:** reading optional configuration with a safe default.
- **Don't apply when:** the file is mandatory, or silently falling back would hide a security-relevant misconfiguration.
- **Strength:** core
- **Basis:** both (comments at `src/locale/locale_map.c:95-98`, `src/passwd/nscd_query.c:62-65`)
- **Transfer:** any language

### MUSL-ERR-011: On any password-hashing failure, return a fixed string that can never equal a valid hash or the input setting; never NULL and never a partial result.

- **Rationale:** callers that compare `crypt()` output with a stored hash without checking for NULL still fail safely. Choosing a failure token that differs from the setting means a `*` entry in a shadow file can never match.
- **Evidence:**
  - `src/crypt/crypt_md5.c:7`, `:282-283`: header states "on error \"*\" is returned"; the code does so unless both the hash and the self-test succeed.
  - `src/crypt/crypt_sha512.c:8`, `:368-369`; `src/crypt/crypt_sha256.c:8`, `:319-320`: the same.
  - `src/crypt/crypt_blowfish.c:802-805`: `return "*";` unless the self-test passes and a result exists.
  - `src/crypt/crypt_des.c:1015`: `return (setting[0]=='*') ? "x" : "*";`.
- **Check:** every path out of a credential-hashing function returns either a complete valid hash or a constant failure token that the success path cannot produce and that differs from the setting. Violations: returning NULL, an empty string, or the setting itself.
- **Applies when:** an authentication primitive whose output is compared rather than inspected.
- **Don't apply when:** the API returns an explicit status enforced by the type system.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-ERR-012: Report maths errors only through IEEE floating-point exception flags, never errno, producing exceptional results through small `__math_*` helpers that compute them with a real floating-point operation behind a barrier.

- **Rationale:** `math_errhandling` is fixed to `MATH_ERREXCEPT`, so the hardware sets the flags and there is no errno store on the hot path. A constant such as `HUGE_VAL` would give the right value but raise no flag, and the compiler could fold the expression; a barrier on one operand forces the operation to run. The helpers also keep cold code out of the hot function.
- **Evidence:**
  - `include/math.h:26-28`: `#define math_errhandling 2`, which is `MATH_ERREXCEPT`.
  - Search: `rg errno src/math src/complex src/fenv` finds nothing.
  - `src/math/__math_xflow.c:5` (`fp_barrier(sign ? -y : y) * y`), `src/math/__math_divzero.c:5` (`fp_barrier(...) / 0.0`), `src/math/__math_invalid.c:5` (`(x - x) / (x - x)`), `src/math/__math_oflow.c:5`.
  - `src/math/log.c:65-66` (`log(0)` returns `__math_divzero(1)`), `src/math/sqrt.c:37-38` (`__math_invalid`), `src/math/exp.c:89-92`, `src/math/powf.c:179-182`, `src/math/sqrtf.c:26-27`: callers.
  - Search: 13 files in `src/math` outside the helpers call `__math_*`.
- **Check:** grep maths code for `errno` (any hit is a violation); overflowing, underflowing or invalid results come from arithmetic the compiler cannot fold. Violation: `return INFINITY;` or `return NAN;` where the standard requires a flag.
- **Applies when:** the platform has IEEE 754 flags and the standard allows flags-only reporting.
- **Don't apply when:** callers depend on errno, or the target has no floating-point environment.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### MUSL-ERR-013: Raise a required side-effect exception (inexact, underflow, overflow, invalid) on a path that skips the arithmetic by evaluating a throwaway expression through `FORCE_EVAL`, with a comment naming the exception.

- **Rationale:** the result may already be known (`sin(x) == x` for tiny x), but the standard still requires the flag. `FORCE_EVAL` stores to a volatile of the matching width, so the compiler cannot drop the operation.
- **Evidence:**
  - `src/internal/libm.h:147-151`: comment stating `fp_force_eval` evaluates an expression "for its fenv side-effects only"; `:153-188`: `FORCE_EVAL` dispatches on `sizeof(x)` to a volatile store.
  - `src/math/sin.c:58-59`: "raise inexact if x != 0 and underflow if subnormal", then `FORCE_EVAL(...)`; `src/math/sinl.c:20-21`: the same for long double.
  - `src/math/nextafter.c:24-29`: raise overflow and underflow.
  - `src/math/ilogb.c:14`, `:22`: `FORCE_EVAL(0/0.0f)` raises invalid for `ilogb(0)` and `ilogb(nan)`.
  - `src/math/floor.c:25`: inexact on the early return.
  - Search: 52 files in `src/math` use `FORCE_EVAL`; 35 have a "raise inexact/underflow/overflow/invalid" comment.
- **Check:** every early return that skips arithmetic which would have raised a required flag is preceded by a forced evaluation. Violation: a bare `return x;` where the specification requires inexact.
- **Applies when:** IEEE flags are part of the contract.
- **Don't apply when:** flags are not observable to callers.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### MUSL-ERR-014: Produce NaN and invalid results by arithmetic on the inputs (`x - x`, `x + y`, `(x*y)/(x*y)`), and order checks and barriers so no spurious exception is raised.

- **Rationale:** `x - x` returns a quiet NaN carrying the input's payload and raises invalid only when x is infinite, which is exactly what the standard asks, in one expression. Raising a flag the exact result would not raise is also a conformance bug, and compilers that hoist floating-point operations can raise flags on paths that never run.
- **Evidence:**
  - `src/math/sin.c:65-67` ("sin(Inf or NaN) is NaN", `return x - x;`), `src/math/sinf.c:63-65`, `src/math/sinl.c:16-17`, `src/math/__rem_pio2.c:164-165`.
  - `src/math/nextafter.c:9-10` (`return x + y;`), `src/math/fmodl.c:16-17` (`return (x*y)/(x*y);`), `src/complex/ctanh.c:109-110`.
  - Search: of `src/math` and `src/complex`, only `nan.c`, `nanf.c` and `nanl.c` contain `return NAN;`.
  - `src/math/exp.c:80-83`: "Avoid spurious underflow for tiny x".
  - `src/math/pow.c:289-291`, `src/math/powf.c:153-155`: "Without the barrier some versions of clang hoist the 1/x2 and thus division by zero exception can be signaled spuriously."
  - `src/math/sinh.c:25-28`: "this branch avoids spurious underflow".
  - `src/math/lrint.c:20-21`, `:46-49`: no spurious inexact with an overflow.
  - `src/complex/ctanh.c:92-94`: a special case "only needed to avoid a spurious invalid exception".
- **Check:** NaN and infinity paths return an expression built from the inputs; each early-out is ordered so no operation before it raises a flag the final result does not justify. Violations: `return NAN;` (loses payload and flag); a division computed ahead of a branch that discards it.
- **Applies when:** IEEE semantics, payload propagation and flags are required.
- **Don't apply when:** flags are ignored, or the language or mode has no IEEE arithmetic.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-ERR-015: Install files by writing a temporary next to the destination and renaming it into place, removing the temporary on any failure.

- **Rationale:** overwriting a live libc or dynamic linker in place can break the running system partway through. Rename is atomic, so a failed install never leaves a truncated file.
- **Evidence:**
  - `tools/install.sh:3-5`: header comment, an "actually-safe install command which installs the new file atomically".
  - `tools/install.sh:30` (`tmp="$dst.tmp.$$"`), `:46` (`trap 'rm -f "$tmp"' EXIT INT QUIT TERM HUP`), `:59` (`mv -f "$tmp" "$2"`).
  - `Makefile:57`: `INSTALL = $(srcdir)/tools/install.sh`, used by every install rule (`Makefile:192-213`).
- **Check:** look for install or deploy steps that copy over the destination in place for files that may be in use.
- **Applies when:** replacing files that running processes may be using.
- **Don't apply when:** the destination is a fresh staging directory nothing reads during the install.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## MEM: Memory and ownership

### MUSL-MEM-001: Keep malloc replaceable: route library-internal allocations whose memory never reaches the application to the hidden `__libc_*` allocator by `#define` at the top of the file, define every allocator name the file must not use to `undef`, and when the application has replaced malloc, disable paths that would mix the two allocators.

- **Rationale:** an application may interpose malloc. Library state (atexit lists, locales, aio maps, spawn actions, dynamic-linker data) must not be split across two allocators or freed by the application's `free`. Defining unused names to the undeclared identifier `undef` turns an accidental call into a build error and documents which calls the file may make. A partial replacement (malloc and free but not aligned_alloc) would otherwise hand libc memory to the application's `free`, so failing with `ENOMEM` is safer than heap corruption.
- **Evidence:**
  - `src/include/stdlib.h:13-17`: hidden `__libc_malloc`, `__libc_malloc_impl`, `__libc_calloc`, `__libc_realloc`, `__libc_free`.
  - `src/malloc/lite_malloc.c:106-118`: `__libc_malloc` calls the implementation; public `malloc` is only a weak alias. `src/malloc/free.c:3-6`, `src/malloc/realloc.c:3-6`: public wrappers forward. `src/malloc/libc_calloc.c:1-4`: calloc built a second time under the hidden name.
  - `src/exit/atexit.c:7-10`: `malloc`, `calloc` to `__libc_*`; `realloc`, `free` to `undef`.
  - `ldso/dynlink.c:35-38`: all four to `__libc_*`.
  - `src/aio/aio.c:14-17`: all four. `src/process/fdop.h:14-17`: `realloc` is `undef`. `src/thread/pthread_atfork.c:6-9`: only `malloc` allowed. `src/thread/sem_open.c:17-20`: `realloc` and `free` are `undef`.
  - `src/time/__tz.c:12-15`, `src/locale/newlocale.c:7-10`, `src/locale/locale_map.c:10-13`, `src/locale/duplocale.c:6-9`: only `malloc`; `src/locale/dcngettext.c:15-18`: `malloc`, `calloc`; `src/locale/freelocale.c:4-7`: the reverse, only `free`.
  - Search: 13 consumer files (`src/` and `ldso/`, excluding the allocator implementations) carry the four-line block; 8 of them define `free` to `undef`.
  - `ldso/dynlink.c:2049-2055`: comment "harden against the possibility of incomplete replacement", setting `__malloc_replaced` and `__aligned_alloc_replaced`.
  - `src/malloc/mallocng/glue.h:42` (`DISABLE_ALIGNED_ALLOC`), `src/malloc/mallocng/aligned_alloc.c:17-20`, `src/malloc/oldmalloc/aligned_alloc.c:15-19`: aligned_alloc fails with `ENOMEM` unless it was replaced too.
  - `src/malloc/calloc.c:41`: the "already zero" shortcut is trusted only when `!__malloc_replaced`.
- **Check:** in library code, every allocation of memory never returned to the user names the internal allocator, and the file poisons the allocator names it does not need. Every entry point that inspects allocator internals consults the "replaced" flags. Violations: internal code calling public `malloc` for private state; freeing internal memory with public `free`; a redirect block that leaves unused names callable; a helper that reads chunk headers that might belong to a foreign allocator.
- **Applies when:** a library lets applications replace or interpose the allocator but needs a private one for itself.
- **Don't apply when:** the allocator is fixed and not interposable, or the language runtime owns allocation.
- **Strength:** core
- **Basis:** both (stated at `ldso/dynlink.c:2049-2051`)
- **Transfer:** C-specific

### MUSL-MEM-002: Allocate only where the interface hands memory to the caller; do intermediate work, waiter records and queue nodes in automatic or caller-supplied storage.

- **Rationale:** work that does not touch the heap cannot fail for lack of memory and cannot leak on an error path. Synchronisation primitives must not fail with `ENOMEM`, and a waiter's stack frame lives exactly as long as the wait. Fewer allocations mean fewer failure paths.
- **Evidence:**
  - Search: every `malloc`/`calloc`/`realloc` call in `src/stdio`, `src/string`, `src/stdlib`, `src/multibyte` and `src/ctype` (23 call sites in 14 files) belongs to an interface that returns or owns heap memory: `strdup`, `strndup`, `wcsdup`, `getdelim`, `vasprintf`, scanf `%m`, and the stream constructors (`__fdopen`, `fmemopen`, `fopencookie`, `open_memstream`, `open_wmemstream`).
  - Search: `src/crypt` has no allocation call; `src/crypt/crypt_sha512.c:210-211` keeps hash state on the stack, and `src/crypt/crypt.c:12-13` uses a static buffer for the non-reentrant API.
  - `src/network/lookup_name.c:145`: DNS queries and answers in stack arrays (`abuf[2][ABUF_SIZE]`, 4800 bytes each, `:112`).
  - `src/network/getaddrinfo.c:14-16`, `:101`: addresses, services and canonical name on the stack; one `calloc` for the returned list.
  - `src/regex/regexec.c:208-210`, `:238`: comment "This allocates everything in a single large block with calloc()": one allocation per match.
  - `src/thread/pthread_cond_timedwait.c:6`: "Waiter objects have automatic storage on the waiting thread"; `:64`: `struct waiter node = { 0 };`.
  - `src/thread/pthread_barrier_wait.c:78-80`: the first thread's `struct instance new_inst` is published by pointer.
  - `src/aio/aio.c:213`, `:237-238`: the worker's `struct aio_thread at` lives on its stack and is linked into the queue.
  - `src/process/posix_spawn.c:175-177`: the child's stack and `args` block are on the parent's stack.
  - `src/thread/pthread_create.c:331-336`: `start_args` placed on the new thread's own stack.
- **Check:** count allocation calls on each path. Each must belong to an interface that returns or owns heap memory; bounded intermediate buffers and per-wait records should be locals or passed in. Violations: malloc/free of temporaries per item or inside a loop; heap-allocated wait nodes; stack nodes that stay reachable after the function returns.
- **Applies when:** sizes are bounded and modest (input caps elsewhere ensure it), and records do not outlive the call.
- **Don't apply when:** buffers are large or unbounded, stacks are tiny, or the record must outlive the call.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### MUSL-MEM-003: Make an object and everything with the same lifetime one allocation freed by one call (FILE + cookie + buffer; result records + their strings; thread stack + TLS + descriptor).

- **Rationale:** creation has one failure point that either succeeds or fails, teardown is one call in one place, and backends need no close-time freeing. For threads, one `munmap` can even run from the dying thread. For linked results, a slot number and shared reference count let any tail of the list be freed safely.
- **Evidence:**
  - `src/stdio/__fdopen.c:20-24`, `:41`: comment "Allocate FILE+buffer or fail", one malloc for FILE + UNGET + BUFSIZ, only the struct zeroed.
  - `src/stdio/fopencookie.c:14-18`, `:108-109`; `src/stdio/fmemopen.c:15-19`, `:97`; `src/stdio/open_memstream.c:17-21`: FILE as first member of one struct with cookie and buffer.
  - `src/stdio/fclose.c:34-35`: `free(f)` releases it all (the lazily allocated `getln_buf` is the one separate block); `src/stdio/fmemopen.c:77-80`: `mclose` frees nothing.
  - `src/network/getaddrinfo.c:101-106`, `:112`, `:137`: all records plus the canonical name in one `calloc`, each record storing its `slot`, the first the `ref` count; `src/network/lookup.h:10-18` (`struct aibuf`); `src/network/freeaddrinfo.c:10-15` steps back `b->slot` to the block start and frees when `ref` reaches zero.
  - `src/network/if_nameindex.c:96-106`, `src/network/if_freenameindex.c:6`: array and all name strings in one malloc, released by a plain `free`.
  - `src/regex/glob.c:14-18`, `:22`, `:304`: each match node and its name are one block; `globfree` recovers it with `offsetof(struct match, name)`.
  - `src/thread/pthread_create.c:288-290`: `size = guard + ROUND(stacksize + tls_size + tsd_size)`; `:306-313`: TSD at the top, then TLS, descriptor from `__copy_tls`; `:276-282`: TLS goes into an application stack only when small.
  - `src/thread/pthread_join.c:24`: one `__munmap`; `src/thread/pthread_create.c:163-165` and `src/thread/x86_64/__unmapself.s:6-10`: a detached thread unmaps itself, then exits without touching the stack.
- **Check:** count allocations per object. Compliant: one region carved into parts, one matching free. Violations: a constructor with several mallocs for state that lives as long as the object; a close hook that frees object-owned memory; a returned result needing a nested free walk where one block would do. Buffers the user owns (open_memstream's `*bufp`) are exempt.
- **Applies when:** parts have identical lifetimes and fixed or computable sizes.
- **Don't apply when:** parts have independent lifetimes, must grow independently, or the caller must edit them separately.
- **Strength:** core
- **Basis:** both (stated at `src/stdio/__fdopen.c:20`, `src/stdio/fopencookie.c:108`)
- **Transfer:** C-family

### MUSL-MEM-004: Reserve static storage or pre-built static objects for the common case, allocate only when nothing built-in fits, and check "is this allocated?" before freeing.

- **Rationale:** startup, exit and locale paths then have no failure mode for ordinary programs ("preserve property of no runtime failure paths"); `atexit` works even when malloc is unusable, and the common `newlocale` request is "very fast, and more importantly, fail-safe". Static objects must never reach `free`, so each free routine tests for them.
- **Evidence:**
  - `src/exit/atexit.c:12-20`: "Ensure that at least 32 atexit handlers can be registered without malloc", a static `builtin` block; `:63-72`: `calloc` only once it is full. (`src/exit/at_quick_exit.c:6-8` has the fixed 32-slot array with no fallback.)
  - `src/env/__init_tls.c:30-34`, `:133-146`: `builtin_tls` used unless TLS exceeds it, then mmap.
  - `ldso/dynlink.c:126-130`, `:2013-2015`: the same builtin TLS in the dynamic linker; `:153`, `:1270-1273`: `builtin_deps` with the comment quoted above; `:155`, `:1528-1531`: `builtin_ctor_queue`.
  - `src/stdio/stdout.c:5-17`: stdout is a static FILE with a static buffer, flagged `F_PERM`; `src/stdio/fclose.c:24`: `if (f->flags & F_PERM) return r;` before any free.
  - `src/locale/newlocale.c:38-54`: built-in C, C.UTF-8 and default locales returned when they match, with the comment quoted above; `:15-19`: `__loc_is_allocated`; `src/locale/freelocale.c:11`: frees only allocated locales; `src/locale/c_locale.c:12-15`: the static built-ins.
- **Check:** on init, exit, fatal and default-configuration paths, look for unconditional heap allocation; compliant code uses a static first block or object and allocates only on overflow or a non-default request. Every free routine for such objects tests whether the object is static. Violations: malloc on a path that must not fail for small inputs; freeing an object that may be static.
- **Applies when:** a path must work in low-memory or pre-allocator conditions, and a few small, known cases cover nearly all uses.
- **Don't apply when:** sizes are unbounded and usually large, static memory is scarcer than heap, or callers may mutate the returned object.
- **Strength:** core
- **Basis:** both (stated at `src/exit/atexit.c:12`, `ldso/dynlink.c:1270-1271`, `src/locale/newlocale.c:38-40`)
- **Transfer:** any language

### MUSL-MEM-005: In mallocng, keep allocator metadata out of band, validate every pointer-to-metadata lookup by back-pointer cross-checks and a per-process random secret, and pack the small in-band header into fixed bytes below the user pointer with one meaning per bit field.

- **Rationale:** a heap overflow cannot rewrite free lists or sizes, because none live next to user data. A forged header is rejected because the group's meta must point back to the same group, the slot must be in use, and the meta area must start with an unguessable 64-bit value from `AT_RANDOM`. The in-band header stays four bytes and fully checkable: slot index in the low 5 bits of `p[-3]`, reserved-size code in its top 3 bits, group offset in `p[-2..-1]`, and `p[-4]` selecting a 32-bit offset form.
- **Evidence:**
  - `src/malloc/mallocng/meta.h:17-22`: a group holds only a meta pointer and `active_idx`; `:24-32`: `struct meta` lives elsewhere, with bitfields sized to their range (`last_idx:5`, `freeable:1`, `sizeclass:6`); `:34-35`: `check` is the meta area's first field.
  - `src/malloc/mallocng/meta.h:129-157`: `get_meta` derives the group from the header offset, then asserts `meta->mem == base`, index within `last_idx`, slot in neither `avail_mask` nor `freed_mask`, `area->check == ctx.secret` (`:146`), and the offset within the size class.
  - `src/malloc/mallocng/meta.h:124-127` (`p[-3] & 31`), `:132-138` (16-bit offset or, when `p[-4]` is set, 32-bit offset), `:184-194` (`set_size` packs the reserved count into the top 3 bits, escape value 5).
  - `src/malloc/mallocng/glue.h:44-51`: `get_random_secret` reads `AT_RANDOM`; `src/malloc/mallocng/malloc.c:50`, `:103`: secret set at first use and stamped into each new meta area.
  - `src/malloc/mallocng/malloc.c:58-87`: meta areas come from their own brk pages or mappings.
  - `src/malloc/mallocng/malloc.c:198-201`: group size reduced so offsets fit the 16-bit field (comment).
  - `src/malloc/mallocng/free.c:105`: every free starts with `get_meta`.
- **Check:** in an allocator, locate a block's bookkeeping. Violations: in-band next/prev/size fields next to user data trusted without verification; control pointers rebuilt from user-reachable memory with only structural checks; a header field whose width silently truncates its range.
- **Applies when:** writing an allocator, pool or arena that faces untrusted or buggy callers.
- **Don't apply when:** a tiny trusted allocator where the indirection cost is unaffordable, or clarity matters more than bytes.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MEM-006: Rotate where an allocation starts within its slot on each reuse, and invalidate the header on free, so a freed address is not handed out again at once and a double free or stale header is likely to trap.

- **Rationale:** immediate address reuse turns use-after-free and double-free bugs into silent corruption. Cycling the offset lengthens the interval before reuse, and a poisoned header fails `get_meta`'s checks.
- **Evidence:**
  - `src/malloc/mallocng/meta.h:202-204`: comment "cycle offset within slot to increase interval to address reuse, facilitate trapping double-free"; `:204-222`: the rotation.
  - `src/malloc/mallocng/malloc.c:328-330`: a global counter cycles the offset for individually mmapped chunks.
  - `src/malloc/mallocng/free.c:112-115`: free sets the index byte to 255 and zeroes the offset.
  - `src/malloc/mallocng/aligned_alloc.c:53-57`: the aligned path records its offset to keep cycling possible.
- **Check:** see whether a freed block is returned unchanged by the next same-size request. Violation: strict LIFO reuse with the header left valid after free.
- **Applies when:** writing a hardened allocator, or one meant to expose lifetime bugs.
- **Don't apply when:** cache-hot LIFO reuse matters more and callers are trusted.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### MUSL-MEM-007: Grow buffers and heap areas geometrically, through a temporary pointer so a failed `realloc` keeps the old block, and bound the growth by a cap on the step or on the size.

- **Rationale:** linear growth makes many small mappings or reallocations and fragments the address space; doubling makes fragmentation "asymptotically irrelevant" while a cap bounds over-allocation and keeps size arithmetic from wrapping. Assigning to a temporary keeps the old buffer valid and owned on failure.
- **Evidence:**
  - `src/malloc/lite_malloc.c:77-85`: comment "Geometric area size growth up to 64 pages, bounding waste by 1/8 of the area", `mmap_step` capped at 12.
  - `src/malloc/oldmalloc/malloc.c:154-160` (comment on exponential growth), `:186-192`. (Here `mmap_step` has no cap.)
  - `src/malloc/mallocng/malloc.c:81-87`: meta-area mappings double (`2UL << ctx.meta_alloc_shift`).
  - `src/stdio/getdelim.c:36-56`: grows by half while `m < SIZE_MAX/4`, through `tmp`, retrying at the minimum size before failing.
  - `src/stdio/open_wmemstream.c:50-54`: `2*space+1`, refused past `SSIZE_MAX/4`, through `newbuf`; `src/stdio/open_memstream.c:47-50`: the same growth through `newbuf`.
  - `src/stdio/vfscanf.c:244-247`, `:257-260`: `k+=k+1` through `tmp`.
  - `src/time/__tz.c:149-153`: the TZ cache doubles, capped at `PATH_MAX+2`.
  - `src/search/hsearch.c:48-50`: table size doubles, capped at `MAXSIZE`.
- **Check:** in any growable buffer or arena on a repeated path, growth is a multiple of the current size, each `realloc` assigns to a temporary, and a cap exists where the size product could overflow. Violations: `p = realloc(p, n)`; a fixed increment or exact-fit growth on a path that runs repeatedly.
- **Applies when:** writing a growable container, arena or heap.
- **Don't apply when:** sizes are known in advance, or memory is so tight that over-allocation is unacceptable.
- **Strength:** core
- **Basis:** both (stated at `src/malloc/lite_malloc.c:77-78`, `src/malloc/oldmalloc/malloc.c:154-156`)
- **Transfer:** any language

### MUSL-MEM-008: Use `brk` only defensively: refuse to extend across the stack, fall back to mmap when brk fails, stop using brk after a failure, and make the public `brk`/`sbrk(non-zero)` fail so applications cannot race the allocator.

- **Rationale:** some kernels have buggy brk that can run into the stack, and some return odd initial values. Each allocator checks before extending and degrades to mmap.
- **Evidence:**
  - `src/malloc/lite_malloc.c:13-33`: `traverses_stack_p`, with comment "used to defend against buggy brk implementations that can cross the stack"; `:67-71`: checked before each extension, mmap otherwise.
  - `src/malloc/oldmalloc/malloc.c:132-152`, `:179-180`: the same check and fallback.
  - `src/malloc/mallocng/malloc.c:58-79`: alignment fix for "some ancient kernels", a `PROT_NONE` guard page at the start of brk, and `ctx.brk = -1` to stop using brk after a failure.
  - `src/linux/brk.c:8`, `src/linux/sbrk.c:9`: the public `brk` and `sbrk(non-zero)` fail with `ENOMEM`.
- **Check:** where code extends a contiguous region it does not exclusively own, look for a collision check and a fallback. Violation: trusting brk/sbrk unconditionally.
- **Applies when:** managing memory through a shared, growable region.
- **Don't apply when:** allocating only through mmap or a host allocator.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### MUSL-MEM-009: Keep loaded long-lived objects in append-only lists that are never freed, and retire entries by flag instead of unlinking, so readers can walk the list without a lock.

- **Rationale:** nodes never disappear, so a lock-free reader is safe; the memory cost is bounded by the number of distinct names used, and avoiding `free` keeps it out of static programs.
- **Evidence:**
  - `src/locale/locale_map.c:63-64`: lookup walks `loc_head` with no lock; `:89-90`: push, never freed.
  - `src/locale/dcngettext.c:81`: binding pushed with `a_cas_p`; `:84-89`: old bindings deactivated with `a_store(&q->active, 0)`, not removed.
  - `src/locale/dcngettext.c:243-246`: catalogue pushed with a CAS loop.
  - `src/time/__tz.c:144-146`: stated, "Avoid free so as not to pull it into static programs. Growth strategy makes it so free would have minimal benefit anyway."
- **Check:** a reader of a shared list that takes no lock is correct only if nothing is ever unlinked or freed. Violations: unlinking or freeing nodes of a list read without a lock.
- **Applies when:** the key space is small (locale names, text domains).
- **Don't apply when:** keys come from untrusted input and could grow without bound.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-MEM-010: Load read-only data files through one shared mmap helper that opens them `O_RDONLY|O_CLOEXEC|O_NONBLOCK` and maps them read-only.

- **Rationale:** zone, locale and message files are used in place with no copy and no parsing into the heap; a non-blocking open stops a FIFO from hanging the process, and close-on-exec keeps the descriptor from leaking.
- **Evidence:**
  - `src/time/__map_file.c:6-18`: the helper.
  - Callers: `src/time/__tz.c:175`, `:184`, `src/locale/locale_map.c:78`, `src/locale/dcngettext.c:192`, `src/locale/catopen.c:17`. Search: no other callers in `src/`.
- **Check:** read-only data files opened and read into malloc'd buffers elsewhere in the module are violations.
- **Applies when:** files are read-mostly and may be large.
- **Don't apply when:** the file may be truncated by another process while mapped.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

## TYP: Types and data layout

### MUSL-TYP-001: Handle bytes as `unsigned char`: walk text through `const unsigned char *`, or convert an `int` character argument with `(unsigned char)c`, before comparing or indexing.

- **Rationale:** comparisons, differences and table indexes then come out the same whether plain
  `char` is signed or not, which is what the standard's "interpreted as unsigned char" wording
  requires of string and character functions.
- **Evidence:**
  - `src/string/memchr.c:13-14` (C): `const unsigned char *s = src; c = (unsigned char)c;`.
  - `src/string/memrchr.c:5-6` (C): the same pair.
  - `src/string/strchrnul.c:12` (C): `c = (unsigned char)c;` before searching.
  - `src/string/strcmp.c:6` (C): the difference is taken as `*(unsigned char *)l - *(unsigned char *)r`.
  - `src/multibyte/mbrtowc.c:10` (C): input walked as `const unsigned char *`.
  - `src/stdio/__overflow.c:5` (C): `unsigned char c = _c;`.
  - `src/stdio/vfscanf.c:62` (C): the format is walked as `const unsigned char *p`.
  - `ldso/dynlink.c:176` (A): the loader's private `dl_strcmp` uses the same unsigned difference;
    `ldso/dynlink.c:239` hashes symbol names through `const unsigned char *`.
  - `src/locale/iconv.c:253` (F): each input byte read as `*(unsigned char *)*in`.
  - `src/regex/fnmatch.c:152` (G): `wc = (unsigned char)*p;`.
- **Check:** look for a plain `char` used as an array index, or compared with an `int c` argument,
  without conversion. A violation is `*s == c` with `s` a `char *` and `c` an unconverted int, or
  `table[*s]` with `s` a `char *`.
- **Applies when:** any C code handling text or binary bytes.
- **Don't apply when:** the data really are small signed integers.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### MUSL-TYP-002: Keep kernel-interface structures as private types with userspace field types, separate from the public type for the same concept, and translate between them field by field into a zero-initialised compound literal (or a zeroed object); never cast one to the other.

- **Rationale:** the kernel's `sigaction`, `stat`, `statfs` and time layouts differ from the POSIX
  ones musl exposes and vary by architecture and across the time64 transition. Converting at the
  syscall boundary keeps the public ABI stable, makes each mapping visible and type-checked, and
  zeroing first means padding and fields the kernel does not supply are never stack garbage.
- **Evidence:**
  - `src/internal/ksigaction.h:3-16` (A): generic `struct k_sigaction`, with the comment that an arch
    may override it by a file of the same name; `arch/x86_64/ksigaction.h:3-8` is such an override
    (6 arches provide one).
  - `arch/x86_64/kstat.h:1-5` and `arch/aarch64/kstat.h:1-5` (A): private `struct kstat` whose field
    order differs between arches (`st_nlink` before `st_mode` on x86_64, after it on aarch64).
  - `src/exit/abort.c:20-21` (A): a `struct k_sigaction` compound literal goes straight to
    `SYS_rt_sigaction`.
  - `src/signal/sigaction.c:46-58` (B): public `struct sigaction` copied into `ksa` field by field,
    and the old action copied back the same way.
  - `src/stat/fstatat.c:43-68` (D): `statx` result assigned to `*st` as a `(struct stat){...}`
    compound literal, field by field; `:108-133` does the same from `struct kstat`.
  - `src/stat/statvfs.c:7`, `:17` (D): the kernel buffer is zeroed before the syscall; `:30-42`
    starts from `(struct statvfs){0}` and copies each field.
  - `src/linux/statx.c:22-41` (D): the reverse mapping, starting from `(struct statx){0}`.
  - `src/misc/getrusage.c:10-19` (D): the time64 kernel result is read into a private
    `long long kru64[18]` and converted field by field.
  - `arch/x86_64/bits/stat.h:1-2` (H): "copied from kernel definition, but with padding replaced by
    the corresponding correctly-sized userspace types".
  - `INSTALL:30-31` (H): the build needs neither a Linux host nor Linux kernel headers. The only
    `#include <linux/...>` lines in include/ and arch/ are the pass-throughs
    `arch/generic/bits/kd.h:1`, `vt.h:1`, `soundcard.h:1` (search run).
  - Exception: where the public SysV IPC structs already match the kernel's, the public buffer is
    passed to the kernel and only the time halves are fixed up afterwards
    (`src/ipc/msgctl.c:41-48` with `IPC_HILO` at `src/ipc/ipc.h:24`).
- **Check:** look for a public struct passed directly to a syscall whose layout is not identical by
  ABI, a cast between kernel and public struct pointers, a whole-struct `memcpy` between differing
  layouts, or a conversion that fills a partly initialised object. Compliant code uses a private
  `k`-prefixed (or kernel-named) type and an explicit field-by-field copy.
- **Applies when:** you wrap an external binary interface whose layout you do not control.
- **Don't apply when:** the public type is defined by the ABI to be identical to the external one;
  then a direct pass is the documented contract.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-TYP-003: Decode external binary data with its byte order made explicit: assemble fixed-order fields from bytes with shifts, and for formats that may arrive in either order, detect the order from the magic number and byte-swap; never rely on host order or overlay a struct on the buffer.

- **Rationale:** the code then works on any host byte order and alignment, every byte read can be
  matched to a bounds check, and foreign-endian files are handled rather than misread.
- **Evidence:**
  - `src/time/__tz.c:109-112` (F): `zi_read32` builds a big-endian value from four bytes.
  - `src/locale/iconv.c:168-194` (F): `get_16`/`put_16`/`get_32`/`put_32` take the byte order as an
    argument.
  - `src/locale/__mo_lookup.c:4-14` (F): the byte order of a `.mo` file is taken from its magic
    number and every word goes through `swapc`.
  - `src/passwd/nscd_query.c:83-100` (F): on a reply in the wrong order the request is retried
    byte-swapped and the reply swapped back.
  - `src/network/dns_parse.c:13-14`, `:26` (G): counts and lengths as `r[4]*256 + r[5]`.
  - `src/network/ns_parse.c:26-34` (G): `ns_get16`/`ns_get32` from shifts.
  - `src/network/res_mkquery.c:38-39` (G): the query ID written as two bytes.
  - `src/network/res_msend.c:294` (G): the TCP length prefix as `alen_buf[i][0]*256 + alen_buf[i][1]`.
  - `src/crypt/crypt_sha512.c:62-69` and `:115-122` (G): big-endian loads and length encoding byte by
    byte; `src/crypt/crypt_md5.c:101-108` the little-endian length the same way.
  - Scope: musl does read whole 32-bit words from aligned files whose order
    is known or detected (`src/locale/catopen.c:12`, `be32toh(*(uint32_t *)(p))`; `__mo_lookup.c:11`),
    so "byte by byte only" does not hold. What holds is that the order is always explicit.
- **Check:** look for casts of a file, socket or digest buffer to a struct pointer, and for wider
  integer loads from such a buffer with no byte-order conversion (`ntohs(*(uint16_t *)p)` on
  unaligned data is also a violation).
- **Applies when:** parsing or producing any file or wire format.
- **Don't apply when:** the data was produced by the same process and native layout is the format.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-TYP-004: Build constant data at compile time as `const` tables: designated initializers or small table-building macros, `\0`-separated string tables walked linearly instead of pointer arrays, and large or generated tables in their own data files; never construct a fixed table at run time.

- **Rationale:** `const` data sits in shareable read-only pages, needs no initialisation code,
  locking or once-flag, and a packed string needs no load-time relocations in position-independent
  code (stated in `regerror.c` and `crypt_des.c`). Keeping generated or shared tables in separate
  files keeps the logic readable and the table defined once.
- **Evidence:**
  - `src/stdio/vfprintf.c:47-49` (C): `S(x)` maps characters to indexes in the `static const`
    printf state table.
  - `src/string/strsignal.c:18-22` (C): `[SIGHUP] = 1` designated-initializer remap.
  - `src/multibyte/internal.c:3-26` (C): `C/D/E/F` macros compute the UTF-8 decoder table at compile
    time.
  - `src/ctype/__ctype_b_loc.c:3-7` (C): `X()` byte-swaps entries per endianness at compile time.
  - `src/math/exp_data.h:11-24` and `src/math/exp_data.c:1-2` (E): one shared table as
    `extern hidden const struct exp_data`, its dimensions from macros in the header; `src/math/exp.c:13-22`
    names fields through file-local `#define`s. All 9 `src/math/*_data.h` headers use
    `extern hidden const` (search run). A table used by one function stays `static const` in that
    file (`src/math/exp10.c:7`).
  - `src/locale/iconv.c:65-71` (F): generated tables spliced in as `{ #include "legacychars.h" }`,
    with type and dimensions declared in the code; `src/locale/gb18030.h:1` begins directly with
    numbers.
  - `src/locale/langinfo.c:5-10` and `:62` (F): `\0`-separated strings walked by index.
  - `src/time/__tz.c:131-132` and `:181` (F): zoneinfo search paths as one packed string.
  - `src/regex/regerror.c:9-10`, `:12-28`, `:33` (G): "Converted to single string ... to remove the
    need for data relocations at runtime", walked with `strlen(s)+1`.
  - `src/network/gai_strerror.c:4-17`, `:22` and `src/network/hstrerror.c:5-10`, `:15` (G): the same
    packed table with a trailing `"\0Unknown error"` fallback.
  - `src/crypt/crypt_des.c:1-6`, `:67` (G): table generation code removed in favour of static tables
    "in the interest of minimizing non-shareable memory usage".
  - `ldso/dynlink.c:353-364` (A): `lfs64_list` as one `\0`-separated literal.
- **Check:** look for init functions or once-flags that fill arrays whose contents are known at
  compile time, non-`const` fixed tables, `const char *table[]` message arrays in library code, and
  a table copied into two sources.
- **Applies when:** tables are fixed for the build, especially in shared libraries.
- **Don't apply when:** the data depend on runtime configuration, or a large sparse table needs fast
  random access by index, where an index array may be worth its relocations.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family (the "build fixed data at compile time" idea carries to any language)

### MUSL-TYP-005: Keep public types the application must not look inside free of implementation fields: expose a pointer to an incomplete struct, or opaque storage sized and aligned for the ABI that the library maps to named fields internally; and where a struct's layout is fixed by an ABI, pin its size with computed padding and mark the fixed regions with comments.

- **Rationale:** applications can allocate a `pthread_mutex_t` statically without depending on its
  fields, so the implementation can change within a fixed size. Structs shared with the kernel or
  compiled code stay the same size on every word size, and comments stop a later edit from moving a
  field that asm or the compiler reaches at a fixed offset.
- **Evidence:**
  - `include/alltypes.h.in:85-91` (H): `pthread_attr_t`, `pthread_mutex_t`, `mtx_t`, cond, rwlock and
    barrier types are unions of `int`/`volatile int`/pointer arrays sized by `sizeof(long)`.
  - `src/internal/pthread_impl.h:86-87` (A): `#define _m_type __u.__i[0]`, `_m_lock __u.__vi[1]`
    name the opaque slots inside the library.
  - `include/alltypes.h.in:56` and `:66` (H): `pthread_t` is `struct __pthread *` and `FILE` is a stub
    `struct _IO_FILE { char __x; }`; the real `struct _IO_FILE` is at `src/internal/stdio_impl.h:21`.
  - `include/dirent.h:29` with `src/dirent/__dirent.h:1-9` (D): `DIR` is an incomplete type in the
    public header; its layout lives in the dirent folder, with a comment on the alignment property
    it must keep.
  - `include/regex.h:17` with `src/regex/tre.h:40` (G): `regex_t` exposes `void *__opaque`, which
    the engine maps to its own field.
  - `src/thread/sem_init.c:11-13` (B): `sem_t` is used only through its opaque `__val[]` slots.
  - `src/internal/pthread_impl.h:19-20`, `:34`, `:62-63` (A): "Part 1 ... ABI. Do not change.",
    "Part 2 -- implementation details, non-ABI.", "Part 3 -- the positions of these fields relative
    to the end of the structure is external and internal ABI."
  - `src/internal/stdio_impl.h:26`, `:43` (A): placeholder fields `mustbezero_1`, `mustbezero_2` keep
    slots fixed.
  - `include/signal.h:106` (H): `char __pad[128 - 2*sizeof(int) - sizeof(long)]` keeps `siginfo_t` at
    128 bytes; `:189` the same for `struct sigevent` at 64.
  - `include/sys/socket.h:376` (H): `__ss_padding[128-sizeof(long)-sizeof(sa_family_t)]`.
  - `include/sys/stat.h:173-174` (H): reserved trailing words in `struct statx`.
  - `include/alltypes.h.in:44` (H): unnamed bit-fields sized from `sizeof(time_t)-sizeof(long)` and
    placed by `__BYTE_ORDER` put a 32-bit `tv_nsec` where the kernel expects a 64-bit field.
  - `src/dirent/readdir.c:7-8` (D): a negative-array-size check pins the alignment the comment in
    `__dirent.h` demands.
- **Check:** a public header that shows the real fields of an object only the library manipulates is
  a violation. For a struct that crosses an ABI boundary, its total size must be fixed by
  construction (computed padding, reserved words), not drift with member types; a field reached
  from asm or by the compiler sitting among ordinary fields with no comment is a violation.
- **Applies when:** callers must be able to allocate an object whose internals you want to keep
  changeable, or a struct is shared with a kernel, compiler or other binaries.
- **Don't apply when:** callers are meant to read the fields (`struct stat`, `struct tm`), or the
  struct is private and recompiled with every user.
- **Strength:** core
- **Basis:** both (the pthread struct regions are stated; the rest is practised)
- **Transfer:** C-family

### MUSL-TYP-006: Pack a lock's or lifecycle's whole state into one `int` updated only by CAS or swap, with reserved bit patterns or enumerated values for each state, and store the process-shared choice pre-encoded as the futex private-flag value.

- **Rationale:** every transition is a single atomic on the word the futex waits on, so no separate
  flag can tear against it; when two threads race to end or hand off an object, the CAS outcome
  decides who owns the remaining work. Storing "shared" as 0 or 128 turns the flag argument on every
  wait and wake into `x ^ 128` with no branch.
- **Evidence:**
  - `src/thread/__lock.c:3-17`: the documented encoding (sign bit = locked, rest = congestion count).
  - `src/thread/pthread_mutex_trylock.c:11`, `:24`, `:32`, `:35`: owner tid in the low 30 bits,
    `0x3fffffff` = not recoverable, `0x80000000` = waiters, `0x40000000` = owner died.
  - `src/thread/pthread_rwlock_tryrdlock.c:9-10`: `0x7fffffff` = write-locked, `0x7ffffffe` = reader
    limit.
  - `src/thread/sem_post.c:16-18`: the value with a `0x80000000` waiters bit, changed by `a_cas`.
  - `src/aio/aio_suspend.c:48-50` and `src/aio/aio.c:357`: `__err` carries a `0x80000000` waiter
    bit that `aio_error` masks off.
  - `src/thread/pthread_create.c:74-76` and `src/thread/pthread_detach.c:6-13`: "the loser is
    responsible for freeing thread resources"; a failed detach CAS joins instead.
  - `src/thread/pthread_once.c:13-36`: documented states 0-3 driven by `for (;;) switch (a_cas(...))`.
  - `src/aio/aio.c:384-387` and `:177-178`: `running` goes 1 to -1 ("running-with-waiters") and back
    to 0 by swap, waking only when it was -1.
  - `src/thread/sem_init.c:13`, `src/thread/pthread_rwlock_init.c:6`: the shared choice stored as
    `0`/`128`; used as `priv` at `src/thread/sem_post.c:7`, `src/thread/pthread_rwlock_unlock.c:5`,
    `src/thread/pthread_mutex_unlock.c:9`, `src/thread/pthread_mutex_timedlock.c:24`, `:63`,
    `src/thread/pthread_create.c:129`.
- **Check:** find lock or lifecycle state with more than one field mutated under contention, a
  check-then-set on a shared flag, a race where neither side (or both) frees, or an
  `if (shared) flags = X; else flags = Y;` on every operation.
- **Applies when:** building futex-style or lock-free primitives, or two threads may end or hand off
  an object concurrently.
- **Don't apply when:** a higher-level mutex already serialises the state cheaply.
- **Strength:** local
- **Basis:** both (stated in `__lock.c`, `pthread_once.c`, `pthread_create.c`)
- **Transfer:** C-family (the "one atomic word, loser owns the cleanup" idea carries to any language
  with atomics)

### MUSL-TYP-007: Give every stream buffer that `ungetc` can reach `UNGET` bytes of slack below `buf`, so pushback is a pointer decrement into storage that already exists.

- **Rationale:** `ungetc` (and the scanners) can push back up to `UNGET` bytes on any user-visible
  FILE, including unbuffered and caller-buffered ones, without moving data.
- **Evidence:**
  - `src/internal/stdio_impl.h:7`: `#define UNGET 8`.
  - `src/stdio/__fdopen.c:21`, `:41`: the allocation includes `UNGET` and `buf` starts after it.
  - `src/stdio/stdin.c:5-8`, `src/stdio/stdout.c:5-8`: `buf[BUFSIZ+UNGET]`, `.buf = buf+UNGET`.
  - `src/stdio/stderr.c:5-7`: an `UNGET`-byte array even for the unbuffered stream.
  - `src/stdio/setvbuf.c:16-18`: a user buffer smaller than `UNGET` is not adopted; otherwise `buf`
    starts `UNGET` bytes in.
  - `src/stdio/fopencookie.c:17`, `:123-124` and `src/stdio/fmemopen.c:18`, `:103-104`: the same slack
    in every other FILE the user can hold.
  - `src/stdio/ungetc.c:10`, `:15`: the bound check and the decrement.
  - Scope: FILEs built internally for the scanners and never handed to the user omit the slack,
    because their pushback only steps `rpos` back over bytes already read (`src/stdio/vsscanf.c:21`,
    `src/stdio/vswscanf.c:31`); the write-only `open_memstream` omits it too
    (`src/stdio/open_memstream.c:86-89`).
- **Check:** every FILE construction that the user can pass to `ungetc` sets `buf` at least `UNGET`
  bytes into its storage. A violation is `f->buf = storage` for such a readable stream.
- **Applies when:** a buffered reader must support a bounded pushback.
- **Don't apply when:** the stream is write-only or private to code that never writes pushback.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-TYP-008: Reinterpret floating-point bits only through unions (compound-literal macros, local unions, or the shared `union ldshape`), never through pointer casts or `memcpy`, and describe the long double layout once, selected by `LDBL_MANT_DIG`, `LDBL_MAX_EXP` and `__BYTE_ORDER`, ending in `#error`.

- **Rationale:** union punning is defined in C and keeps values in registers without breaking strict
  aliasing. One layout description means every long double routine reads the same named fields
  (`i.se`, `i.m`, `i2.hi`), and a new format fails at compile time instead of computing wrong bits.
- **Evidence:**
  - `src/internal/libm.h:190-193` (A): `asuint`, `asfloat`, `asuint64`, `asdouble` as
    compound-literal unions.
  - `src/internal/libm.h:10-60` (A): the five `union ldshape` branches (ld64, ld80 LE/BE, ld128
    LE/BE), then `#error Unsupported long double representation`; `:20-21` states the m68k
    alignment assumption.
  - `src/internal/complex_impl.h:12-13` (A): `__CMPLX` builds a complex value through a union.
  - `src/math/frexp.c:6`, `src/math/nextafter.c:5` (E): local unions.
  - `src/math/fma.c:6` (E): its own `ASUINT64` union macro.
  - `src/math/frexpl.c:11-26` (E): code reads only `u.i.se` through `union ldshape`.
  - `src/math/sqrtl.c:257-258` (E): the file's own `#error unsupported long double format`.
  - `src/fenv/powerpc64/fenv.c:14`, `:24` (E): union compound literals move the FPSCR between
    double and long.
  - `include/math.h:55-64` (H): the public `__FLOAT_BITS`/`__DOUBLE_BITS` helpers behind
    `fpclassify` and `signbit` use local unions.
  - Search: no `*(uint32_t *)&x`/`*(uint64_t *)&x` puns and no `memcpy` in `src/math`,
    `src/complex` or `src/fenv`; `union ldshape` appears in 41 files.
  - Note: the A-area files here (`libm.h`, `complex_impl.h`) are the maths library's own internal
    headers; the rule is about float handling, which only maths code and `include/math.h` do.
- **Check:** grep for `*(T *)&` on float objects and for `memcpy` between float and integer objects;
  check that platform-varying float layouts are described once and selected by type properties,
  not arch names.
- **Applies when:** C code inspects IEEE bit patterns.
- **Don't apply when:** the code is C++, where union punning is undefined (use `std::bit_cast` or
  `memcpy`), or the type's layout is fixed everywhere.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-TYP-009: Declare floating intermediates as `double_t`/`float_t`, choose rounding constants by `FLT_EVAL_METHOD`, and narrow explicitly with `eval_as_double`/`eval_as_float` where the result is returned.

- **Rationale:** on excess-precision targets (x87, `FLT_EVAL_METHOD==2`) the evaluation type avoids
  extra stores, the explicit narrowing puts rounding where the author chose, and the `toint`
  round-to-integer trick needs the epsilon of the type the arithmetic really runs in.
- **Evidence:**
  - `src/internal/libm.h:99-114`: `eval_as_float`/`eval_as_double` with a comment on excess precision
    and `-ffloat-store`.
  - `src/math/rint.c:5-10`: `EPS` chosen by `FLT_EVAL_METHOD`, then `static const double_t toint = 1/EPS`.
  - `src/math/__rem_pio2.c:22-26`: the same selection.
  - `src/math/pow.c:38`: "double_t for better performance on targets with FLT_EVAL_METHOD==2".
  - `src/math/exp.c:133`: `return eval_as_double(scale + scale * tmp);`.
  - `configure:354-355`: the build asks for `-fexcess-precision=standard`, or `-ffloat-store` on i386.
  - Search: 60 files use `double_t`/`float_t`, all in `src/math`, `src/complex` and `libm.h`.
- **Check:** in FP code that must round correctly, temporaries use the evaluation type and the final
  narrowing is explicit. A violation is a rounding constant tied to `DBL_EPSILON` when the arithmetic
  may run in long double.
- **Applies when:** the target set includes excess-precision FPUs.
- **Don't apply when:** only `FLT_EVAL_METHOD==0` targets (SSE, NEON class).
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

## MAC: Macros and preprocessor

### MUSL-MAC-001: Make configuration switches always-defined compile-time constants (0/1 macros, syscall-number equalities, `sizeof` tests) and choose between branches with a plain `if`, not `#if`, whenever both branches compile on every target.

- **Rationale:** both paths are parsed and type-checked on every build, so code used only on FDPIC,
  NOMMU, MIPS, 32-bit or time64 targets cannot rot unnoticed on x86_64, and the optimiser removes
  the dead branch at no cost.
- **Evidence:**
  - `ldso/dynlink.c:755`, `:1252`, `:2238`, `:2287` (A): `if (DL_FDPIC ...)`; `:647`, `:804` use
    `DL_NOMMU_SUPPORT` in expressions; `:544` `if (TLSDESC_BACKWARDS)`; `ldso/dlstart.c:120`
    `if (NEED_MIPS_GOT_RELOCS)`. `#if DL_FDPIC` is kept where the struct layout changes
    (`ldso/dynlink.c:64-68`).
  - `src/stat/utimensat.c:25`, `:28` and `src/select/ppoll.c:16`, `:20` (D):
    `SYS_x == SYS_x_time64` in ordinary conditions.
  - `src/linux/timerfd.c:18-19` (D): `sizeof(time_t)>4`; `src/stat/fstatat.c:143`: a `sizeof`
    comparison of the kstat field.
  - `src/misc/setrlimit.c:27` (D): `if (SYSCALL_RLIM_INFINITY != RLIM_INFINITY)`.
  - `src/malloc/mallocng/free.c:122` with `src/malloc/mallocng/glue.h:27` (D): `USE_MADV_FREE`
    defined 0 and tested by `if`; `src/malloc/mallocng/malloc.c:360` `RDLOCK_IS_EXCLUSIVE`.
  - `src/internal/libm.h:63-65`, `:67-68` (E): `WANT_ROUNDING 1`, `WANT_SNAN 0`, with
    `#error SNaN is unsupported` if turned on; `src/math/exp.c:57`, `:83` test `WANT_ROUNDING` in
    `if` and `?:`.
  - `src/math/sqrt.c:6`, `:148` (E): `#define FENV_SUPPORT 1`, then `if (FENV_SUPPORT)`.
  - `src/network/getsockopt.c:18` (G): `if (SO_RCVTIMEO == SO_RCVTIMEO_OLD) break;`.
  - Exceptions, as the rule allows: `#if TOINT_INTRINSICS` (`src/math/exp.c:101`) because one branch
    uses intrinsics absent elsewhere; `#ifdef SYS_x` where the symbol may not exist (MUSL-PRT-003).
- **Check:** look at `#if` blocks whose condition is a constant expression and whose bodies use only
  identifiers that exist on every target; those should be `if`. A flag tested with `#ifdef` that
  may simply be absent is also a violation: switches are always defined.
- **Applies when:** the switch is a compile-time constant and both branches are valid code on every
  target.
- **Don't apply when:** a branch names a type, field, header or symbol absent on some targets.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language with constant folding

### MUSL-MAC-002: Let a platform header announce that it supplies a primitive or value by defining a macro of the same name (`#define a_cas a_cas`), and have the shared header provide the default only under `#ifndef` that name, giving constants an arch may lack an unmatchable value rather than leaving them undefined.

- **Rationale:** each arch implements only what its hardware does well and everything else is
  derived generically (`a_swap` from `a_cas`, `a_cas` from LL/SC); generic code can use every name
  unconditionally, so there is no registry, no configure step, and no `#ifdef` at use sites.
- **Evidence:**
  - `arch/x86_64/atomic_arch.h:1-2`, `:19-20`, `:28-29` (A): `#define a_cas a_cas` and friends, each
    before its inline function; `arch/aarch64/atomic_arch.h:1-2`, `:9-10` supplies only `a_ll`/`a_sc`
    (plus `a_cas` at `:23`). 110 `#define a_x a_x` lines across `arch/` (search run).
  - `src/internal/atomic.h:8-29` (A): LL/SC-based fallbacks under `#ifdef a_ll` / `#ifndef a_cas`;
    `:106-115` `a_swap` from `a_cas`.
  - `src/internal/dynlink.h:26-46` (A): "These enum constants provide unmatchable default values for
    any relocation type the arch does not use"; `arch/x86_64/reloc.h:3-12` maps the ones x86_64 has.
    `:64-74` default `FDPIC_CONSTDISP_FLAG`, `DL_FDPIC`, `DL_NOMMU_SUPPORT` to 0.
  - `src/internal/syscall.h:9-24` and `src/internal/pthread_impl.h:109-115`, `:125-127` (A): defaults
    for `SYSCALL_RLIM_INFINITY`, `SYSCALL_MMAP2_UNIT`, `__scc`, `TP_OFFSET`, `DTP_OFFSET`,
    `tls_mod_off_t`.
  - `arch/aarch64/fp_arch.h:1-8` with `src/internal/libm.h:8`, `:120-136`, `:153-160` (A): aarch64
    replaces `fp_barrier*` with an empty-asm form; `libm.h` includes `fp_arch.h` first and supplies
    the `volatile` versions under `#ifndef`. `arch/generic/fp_arch.h` is empty (0 bytes).
  - `include/sys/socket.h:20` then `:83-86` (H): `<bits/socket.h>` is included first, then
    `#ifndef SOCK_STREAM` defaults; `arch/mips/bits/socket.h:1-2` overrides them. Also
    `include/sys/socket.h:199`, `include/limits.h:40-46`, `include/sys/stat.h:59`.
  - `src/malloc/mallocng/glue.h:53-55` (D): `PAGESIZE` defaults to `PAGE_SIZE` unless the arch's
    limits header provides it; `src/malloc/mallocng/meta.h:43-45` adds a runtime field only when it
    does not.
- **Check:** for each optional per-platform primitive or constant, there is one `#ifndef name`
  default in the shared header and overrides define the matching macro. Violations: per-arch `#if`
  lists or scattered `#ifdef ARCH_THING` at use sites, an arch parameter used with no default, a
  shared block duplicated per arch, or a default defined unconditionally so the override is unused
  or clashes.
- **Applies when:** many backends each provide a different subset of a primitive or constant set.
- **Don't apply when:** every backend must implement everything (then a missing definition should be
  `#error`, see MUSL-INV-003), or the language has traits or overloading.
- **Strength:** core
- **Basis:** both (stated in `dynlink.h`; practised elsewhere)
- **Transfer:** C-family

### MUSL-MAC-003: When a header offers a function as a macro, keep the real function declared beside it and define it out of line, after `#undef` or with the name in parentheses so the body can reuse the macro.

- **Rationale:** callers get the inline expansion, while the standard's requirements still hold: the
  function's address can be taken and the macro can be `#undef`ed. The parenthesised definition
  generates the symbol from the very same expression.
- **Evidence:**
  - `src/internal/stdio_impl.h:97-106` (C): internal macros for `feof`, `ferror`, `getc_unlocked`,
    `putc_unlocked`; `src/stdio/feof.c:3` `#undef feof`; `src/stdio/getc_unlocked.c:3-5`
    `int (getc_unlocked)(FILE *f) { return getc_unlocked(f); }`; `src/stdio/putc_unlocked.c:3-5`.
  - `include/ctype.h:31` with `src/ctype/isalpha.c:2-6` (C, H): public `isalpha` macro, real function
    defined after `#undef isalpha` with the same expression.
  - `include/complex.h:108` with `src/complex/creal.c:3-5` and `src/complex/cimag.c:3-5` (E, H):
    `double (creal)(double complex z) { return creal(z); }`.
  - `include/pthread.h:90-93` with `src/thread/pthread_equal.c:4-9` (B, H): the prototype sits before
    the macro, and the real function exists.
  - `include/stdio.h:62-68` (H): `extern FILE *const stdin;` then `#define stdin (stdin)`, so the name
    is testable with `#ifdef` and still an object.
  - `arch/x86_64/bits/signal.h:10-11` (H): `enum { REG_R8 = 0 }; #define REG_R8 REG_R8`, making enum
    constants testable with `#ifdef`; `include/setjmp.h:41` `#define setjmp setjmp`.
- **Check:** for every function-like macro that shadows a function name, find the prototype and the
  out-of-line definition, and confirm the definition uses `#undef` or `(name)`. A violation is a
  macro with no real function, a function body that differs from the macro, or an enum constant
  users are expected to probe with `#ifdef` that has no self-defining macro.
- **Applies when:** a tiny function is hot enough to inline in callers but must remain a real symbol.
- **Don't apply when:** C99 `inline` with an extern definition does the job, or the name is a pure
  macro with no function behind it.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-MAC-004: Inside the implementation, rebind well-known names by macro to private objects or substitutes (`#define libc __libc`, `#define stdin (&__stdin_FILE)`, `#define malloc __libc_malloc`), placed in a private header or at the top of the file before any use, and never in installed headers.

- **Rationale:** the source keeps reading like ordinary C while the binding (hidden object,
  loader-safe helper, thread-local accessor, internal allocator) is chosen in one place for the
  whole file. Defining a name to `undef` makes any use of it in that file fail to compile.
- **Evidence:**
  - `src/internal/libc.h:37-38` (A): `extern hidden struct __libc __libc; #define libc __libc`.
  - `src/internal/pthread_impl.h:16` (A): `#define pthread __pthread`.
  - `src/include/stdio.h:8-18` (A): `stdin`/`stdout`/`stderr` redefined to hidden FILE objects.
  - `src/include/errno.h:11-12` (A): `errno` bound to the hidden `___errno_location`.
  - `src/internal/locale_impl.h:44-45` (A): `MB_CUR_MAX` recomputed from the thread's locale.
  - `ldso/dynlink.c:178` (A): `#define strcmp(l,r) dl_strcmp(l,r)`.
  - `src/thread/sem_open.c:17-20`, `src/aio/aio.c:14-17` (B), `src/locale/newlocale.c:7-10`,
    `src/time/__tz.c:12-15` (F), `src/malloc/libc_calloc.c:1-2` (D): the allocator names rebound at
    the top of the file, unused ones to `undef`. The allocation policy itself is MUSL-MEM-001; these
    are cited here as the same macro-rebinding technique used outside the internals area.
- **Check:** a rebinding belongs in a private header or at the top of the file, before any use.
  Violations: a redirect buried mid-file after the name was already used, or one that leaks into an
  installed header.
- **Applies when:** internal code needs a different binding for a familiar name and the scope of the
  redirect is controlled.
- **Don't apply when:** the macro could escape into consumer code, or a plain rename is clearer.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-MAC-005: Define a list of keys and values once, in a header made only of `E(key, value)` lines, and include it several times under different `E` definitions to build each matching table.

- **Rationale:** one source of truth for codes and messages; the struct of char arrays it builds plus
  an offset table needs no relocations, unlike a `const char *[]`.
- **Evidence:**
  - `src/errno/__strerror.h:1-4`: states the multiple-include scheme; `:6-110` the list.
  - `src/errno/strerror.c:14-22`: the first two inclusions build the string struct and its contents;
    `:24-28` the third builds the offset table; `:38` indexes it.
  - Search: this is the only header musl includes more than once in a file, so the rule rests on the
    stated intent in `__strerror.h`, not on repetition.
- **Check:** parallel tables kept in sync by hand are a violation.
- **Applies when:** several tables derive from one list.
- **Don't apply when:** the list is tiny or built at run time.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family (the single-source list idea carries to any language)

### MUSL-MAC-006: Keep a disabled alternative form of a block beside the active one under `#if 0`/`#if 1` (with `#else`), with a comment when the reason is not obvious, rather than deleting it.

- **Rationale:** the reference or unrolled form documents what the compact form computes, and the
  choice can be flipped for comparison; rejected options stay visible with the reason.
- **Evidence:**
  - `src/network/lookup_name.c:244-251` (G): deprecated policy-table rows under `#if 0` with the
    reason in a comment.
  - `src/crypt/crypt_sha512.c:320-351` (G): `#if 1` permutation-table loop, `#else` the 21 unrolled
    `to64` calls.
  - `src/crypt/crypt_blowfish.c:465-487` (G): 16 unrolled `BF_ROUND` lines under `#if 0`, the loop
    active.
  - `src/regex/regexec.c:853-856` (G): an early `break` kept under `#if 0` with an `XXX` note.
  - `src/malloc/oldmalloc/malloc.c:61-63` (D): `#if 1` `a_ctz_64`, `#else` a de Bruijn table.
  - `src/stdio/vfwscanf.c:76-84` (C): an ASCII fast-path for `getwc`/`ungetwc` under a switchable
    `#if 1`.
  - `src/math/tgamma.c:173-174` (E): an alternative `__lgamma_r` kept under `#if 0`.
  - Search: 10 `#if 0`/`#if 1` blocks in src/, ldso/ and include/ in total, so this is a habit
    seen across areas, not a frequent one. One of them, `src/malloc/oldmalloc/malloc.c:111-112`
    (`__dump_heap`), is disabled debug code rather than an alternative.
- **Check:** `rg -n '^#if [01]'`. Each disabled block should be an equivalent or deliberately
  rejected alternative to live code next to it. A violation is unrelated dead code with no
  explanation.
- **Applies when:** a compact implementation replaces a clearer or faster reference form.
- **Don't apply when:** version control holds the history and the alternative adds nothing to
  understanding; delete it then.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MAC-007: Gate each non-ISO declaration in a public header by testing the user's feature-test macros directly, with no layer of derived internal `__USE_*` macros; `features.h` only normalises the inputs.

- **Rationale:** what a header exposes can be read straight from it and checked against the
  standard, and without a feature macro `-std=c99` gives pure ISO C, as the conformance goal
  requires.
- **Evidence:**
  - `include/features.h:4-17`: the only normalisation: `_ALL_SOURCE` to `_GNU_SOURCE`,
    `_DEFAULT_SOURCE` to `_BSD_SOURCE`, and a default of `_BSD_SOURCE` plus `_XOPEN_SOURCE 700` when
    nothing is set and not `__STRICT_ANSI__`.
  - `include/stdio.h:134-136`: the POSIX disjunction gates `fmemopen` and the rest.
  - `include/unistd.h:153-154`: `(defined(_XOPEN_SOURCE) && _XOPEN_SOURCE+0 < 700)` exposes `usleep`
    only for older XSI levels.
  - `include/sys/stat.h:93`: the XSI gate for `mknod`.
  - `arch/x86_64/bits/signal.h:1-2`: arch fragments use the same direct tests.
  - `WHATSNEW:19-23`: the release notes state that POSIX, XSI and GNU interfaces need the matching
    feature macro.
  - Search: `defined(_POSIX_SOURCE)` appears on 41 lines in 33 files under include/ and arch/;
    `_GNU_SOURCE` gates appear in 52 headers; the only `__USE_` names are `__USE_TIME_BITS64`
    (`include/alltypes.h.in:3`) and `__USE_GNU_GETTEXT` (`include/libintl.h:8`), and neither is a
    visibility gate.
- **Check:** look for a public header that declares a POSIX or extension function outside any
  feature gate, or that gates on a library-internal derived macro instead of the user-facing one.
- **Applies when:** a header serves several standards levels and must not pollute a strictly
  conforming program's namespace.
- **Don't apply when:** the header belongs to one project and namespace pollution does not matter.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### MUSL-MAC-008: Define portable spellings of newer keywords (`__restrict`, `__inline`, `_Noreturn`) once in `features.h`, and use only those spellings in public headers.

- **Rationale:** the same header then compiles as C89 with GNU extensions, C99, C11 or C++, with no
  `__STDC_VERSION__` checks scattered around individual prototypes.
- **Evidence:**
  - `include/features.h:19-36`: `__restrict` becomes `restrict` in C99 and nothing on non-GNU C89;
    `__inline` likewise; `_Noreturn` becomes `__attribute__((__noreturn__))` before C11.
  - `include/stdio.h:70-71`: `fopen(const char *__restrict, ...)`.
  - `include/stdlib.h:46`: `_Noreturn void abort (void);`.
  - `arch/x86_64/bits/io.h:1`: `static __inline void outb(...)`.
  - Search: `__restrict` appears 207 times in 31 headers and `_Noreturn` in 9; bare `restrict`
    appears only in its own definition at `include/features.h:20`; bare `inline` never appears in
    include/ or arch bits.
- **Check:** a public header that uses bare `restrict` or `inline`, or repeats version checks around
  individual prototypes, is a violation.
- **Applies when:** headers must work under several language standards or with C++.
- **Don't apply when:** every consumer is built with one known standard.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-MAC-009: Wrap every header that declares functions in `extern "C"` just inside the include guard, and adjust definitions C++ would reject (`NULL`, `wchar_t`, `pthread_t`, function-shadowing macros) with `#ifdef __cplusplus` beside them.

- **Rationale:** the C library's headers are usable from C++ directly, with no wrapper headers, and
  each language difference sits next to the definition it affects.
- **Evidence:**
  - `include/stdio.h:4-6` and `:227-229`: the `extern "C" {` ... `}` pair inside the guard.
  - `include/stdio.h:28-34`: `NULL` is `nullptr` in C++11, `0L` in older C++, `((void*)0)` in C.
  - `arch/x86_64/bits/alltypes.h.in:8-10`: `wchar_t` is typedef'd only `#ifndef __cplusplus`.
  - `include/alltypes.h.in:53-57`: `pthread_t` is `unsigned long` under C++.
  - `include/pthread.h:91-93`: the `pthread_equal` macro is suppressed in C++.
  - Search: 131 of 183 headers in include/ have `extern "C"`. Of the 52 without, the only one that
    declares a function is `include/sys/membarrier.h`, an exception.
- **Check:** a header that declares an external function but has no `extern "C"`, or defines `NULL`
  as `((void*)0)` unconditionally, is a violation.
- **Applies when:** C headers may be consumed by C++.
- **Don't apply when:** the headers are C-only by policy.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-MAC-010: Guard every compiler attribute in a public header with `#ifdef __GNUC__` (or a version test), spell it in the reserved double-underscore form where it is an identifier, and leave out attributes that are only diagnostic.

- **Rationale:** the headers must work with any C compiler, a user macro named `noreturn` or
  `aligned` must not break them, and header semantics should not depend on which warnings a compiler
  offers.
- **Evidence:**
  - `include/errno.h:12-15`: `#ifdef __GNUC__` / `__attribute__((const))` before `__errno_location`;
    `include/pthread.h:85-88` and `include/netdb.h:119-121` the same.
  - `include/setjmp.h:18-19`: `__returns_twice__` under a GCC version test.
  - `include/sys/fanotify.h:16-18`: `__aligned__(8)` under `#ifdef __GNUC__`.
  - `include/stddef.h:21-25`: `__builtin_offsetof` only `#if __GNUC__ > 3`, with a portable fallback.
  - `include/stdalign.h:7-8`: `_Alignas` mapped to `__aligned__` only for pre-C11 GNU compilers.
  - Search: every `__attribute__` line in include/ sits under a `__GNUC__` or `__STDC_VERSION__`
    guard; there are 0 matches for `nonnull`, `warn_unused`, `__format__`, `deprecated` or
    `_FORTIFY_SOURCE`.
  - Exceptions: arch `bits/` fragments use layout-required `__aligned__` unguarded
    (`arch/riscv64/bits/signal.h:22`, `arch/i386/bits/alltypes.h.in:28`), and the one diagnostic
    attribute present is `__format_arg__` in `include/libintl.h:11-15` (guarded), which keeps
    callers' printf format checking working through `gettext`.
- **Check:** look for an unguarded `__attribute__` in a shared public header, an attribute spelled
  without underscores (`aligned` rather than `__aligned__`), or an attribute added only for
  warnings.
- **Applies when:** headers must work with compilers other than GCC/Clang, or a minimal-header
  policy is in force.
- **Don't apply when:** the project relies on compiler diagnostics (format checking, `nonnull`) as
  part of its safety strategy.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

## PRT: Portability and configuration

### MUSL-PRT-001: Never test architecture names in generic code: select by the property that matters (standard limit macros, `__LONG_MAX`, `__BYTE_ORDER`, `LDBL_*`, constant equality), end each width or format chain with `#error`, and reach real arch differences only through fixed-name arch headers or same-named replacement source files.

- **Rationale:** adding a port means adding a directory, not editing generic files; a new arch gets
  the right path automatically when its headers define the constants; and a port to an unhandled
  format fails at build time instead of silently using a wrong default.
- **Evidence:**
  - Search: no `__x86_64__`, `__aarch64__`, `__arm__`, `__i386__`, `__mips__` or `__powerpc__` test
    anywhere in `src/`, `ldso/` or `crt/` (per-arch sub-folders included).
  - `Makefile:50` (H): `-I arch/$(ARCH)` before `-I arch/generic`; `src/internal/libm.h:8` includes
    `fp_arch.h`, which is empty in `arch/generic/`.
  - `Makefile:23-29` (H): any `src/<dir>/<arch>/name.[csS]` replaces `src/<dir>/name.c`, e.g.
    `src/internal/i386/defsysinfo.s`, `crt/x86_64/crti.s` replacing `crt/crti.c`.
  - Fixed hook headers included generically (A): `src/internal/syscall.h:7` (`syscall_arch.h`),
    `src/internal/atomic.h:6`, `src/internal/pthread_impl.h:14`, `src/internal/dynlink.h:62`
    (`reloc.h`), `crt/crt1.c:6` and `ldso/dlstart.c:11` (`crt_arch.h`). All 18 arches provide
    `syscall_arch.h` and `reloc.h`.
  - `src/internal/dynlink.h:10-24` (A): `#if UINTPTR_MAX == 0xffffffff` picks ELF32 or ELF64 types;
    `src/internal/vdso.c:11` and `src/env/__init_tls.c:74-78` choose from `ULONG_MAX`.
  - `src/internal/floatscan.c:12-32` (A): long double chain on `LDBL_MANT_DIG`/`LDBL_MAX_EXP` ending in
    `#error Unsupported long double representation`.
  - `src/network/sendmsg.c:9`, `src/network/recvmsg.c:54` (G): `#if LONG_MAX > INT_MAX` gates the
    `msghdr` padding fix-ups; `src/network/recvmsg.c:12` and `src/network/setsockopt.c:22` test
    `SCM_TIMESTAMP == SCM_TIMESTAMP_OLD`, `SO_RCVTIMEO == SO_RCVTIMEO_OLD`.
  - `include/sys/socket.h:26-32` (H): `msghdr` padding placed by
    `__LONG_MAX > 0x7fffffff && __BYTE_ORDER == ...`; `include/limits.h:29` defines `LONG_MAX` from
    `__LONG_MAX`; `arch/generic/bits/fcntl.h:33` and `arch/generic/bits/sem.h:5` choose by the same
    two macros. All 18 `arch/*/bits/alltypes.h.in` define both.
  - `src/math/expl.c:70` (E): long double variants select by `LDBL_MANT_DIG`/`LDBL_MAX_EXP`, not by
    arch (MUSL-PRT-012).
- **Check:** grep generic sources for predefined arch macros; any hit is a violation. Width, byte
  order and float format tests should use limit or property macros and end in `#error` when a chain
  could fall through. Each per-platform header should have the same name in every port directory.
- **Applies when:** a codebase supports several platforms with a shared core.
- **Don't apply when:** there is one platform, or the code is itself arch-specific and lives in an
  arch directory.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language (platform adapters with a fixed interface, chosen by build path)

### MUSL-PRT-002: Call the newest kernel interface first and fall back only when the result is exactly the error that means "not supported" (`-ENOSYS`, or the one errno a given call uses for that); emulate only flags the fallback can honour and reject the rest with `EINVAL`; cache a costly probe in a `static volatile` that starts at -1.

- **Rationale:** one binary runs on old and new kernels without build-time kernel assumptions, real
  errors (EFAULT, EINVAL, EBADF) pass back untouched instead of being hidden by a fallback, and the
  emulation never pretends to support a flag it cannot.
- **Evidence:**
  - `src/internal/pthread_impl.h:172-173`, `:178-179` (A): private futex op, then the non-private op
    only on `-ENOSYS`.
  - `src/internal/syscall.h:64-70` (A): direct socket syscall, `SYS_socketcall` only on `-ENOSYS`.
  - `ldso/dynlink.c:1424-1426` (A): RELRO `mprotect` failure ignored only for `-ENOSYS`; `:852-853`
    likewise for `DT_TEXTREL`.
  - `src/thread/__wait.c:13-14` and `src/thread/pthread_cond_timedwait.c:52-53` (B): the same futex
    fallback inline.
  - `src/process/fexecve.c:9-13` (B): `execveat`, else the `/proc/self/fd` path, only on `-ENOSYS`.
  - `src/thread/pthread_mutexattr_setrobust.c:4`, `:10-16` (B): the kernel probe cached in a
    `static volatile int` that starts at -1.
  - `src/unistd/pipe2.c:9-21` (D): `pipe2` first; on `-ENOSYS`, flags other than `O_CLOEXEC|O_NONBLOCK`
    get `EINVAL`, the rest are emulated with `fcntl`. `src/unistd/dup3.c:13-19` the same.
  - `src/stat/utimensat.c:39` (D): `if (r != -ENOSYS || flags) return __syscall_ret(r);`.
  - `src/time/clock_gettime.c:82-88` (F): time64 call, then the old call, then `gettimeofday`, each
    step only on `-ENOSYS`.
  - `src/network/socket.c:9-18` (G): on `-EINVAL`/`-EPROTONOSUPPORT` with flags set, retry without
    flags and apply them with `fcntl` (the errors old kernels give for unknown type flags).
  - `src/network/setsockopt.c:17` (G): only `-ENOPROTOOPT` triggers the retry with `_OLD` time
    options.
  - `src/network/res_msend.c:28-29` (G): `CLOCK_MONOTONIC` falls back to `CLOCK_REALTIME` only on
    `ENOSYS`.
  - Search: 49 files under `src/` and `ldso/` test `-ENOSYS`.
- **Check:** every fallback path is guarded by an exact "not supported" test, and unsupported flag
  bits are checked before an emulation. Violations: falling back on any negative result, probing a
  kernel version, silently dropping flags, or re-probing on every call where the probe is costly.
- **Applies when:** one binary must run across platform versions with differing features.
- **Don't apply when:** a minimum platform version that has the new call is enforced; drop the
  fallback.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language (feature-detect by "unsupported" error, not version)

### MUSL-PRT-003: Detect kernel capability at compile time by whether a `SYS_*` number is defined, falling back to the general form (`*at` with `AT_FDCWD`, `*2` with a zero flag, the multiplexed call), and fold legacy and variant syscall names into one canonical name in `syscall.h` so callers use one name.

- **Rationale:** arches differ in which syscalls exist (`open` against `openat`, `mmap2`, `*_time64`,
  `*32`, `SYS_ipc`), and newer arches define only the general forms. The per-arch syscall table is
  the configuration, so no feature list is needed, and doing the aliasing once keeps callers free of
  `#ifdef` chains.
- **Evidence:**
  - `src/internal/syscall.h:78-82` "fixup legacy 16-bit junk", `:122-126` "fixup legacy
    32-bit-vs-lfs64 junk", `:244-250` plain names ensured "even for time64-only archs" with the
    reason stated (A).
  - `src/internal/syscall.h:376-389` (A): `__sys_open` chooses `SYS_open` or `SYS_openat` with
    `AT_FDCWD` once, for every caller.
  - `src/env/__libc_start_main.c:47-51` (A): `SYS_poll` or `SYS_ppoll`.
  - `src/internal/emulate_wait4.c:4` (A): the emulation is compiled only `#ifndef SYS_wait4`.
  - `src/process/posix_spawn.c:25-29` (B): `SYS_dup2` or `SYS_dup3` with 0.
  - `src/unistd/access.c:7-11` (D): `SYS_access` or `SYS_faccessat` with `AT_FDCWD`;
    `src/mman/mlock.c:6-10` `mlock` or `mlock2` with 0; `src/ipc/msgget.c:7-11` the separate call or
    `SYS_ipc`; `src/select/poll.c:8-19` `poll` or `ppoll` with a converted timeout.
  - `src/network/recvmmsg.c:21` (G): the time64 path exists only `#ifdef SYS_recvmmsg_time64`.
  - Not fully held: a few call sites still choose locally instead of in `syscall.h`
    (`src/env/__init_tls.c:134-135` defines `SYS_mmap2` as `SYS_mmap` in place;
    `ldso/dynlink.c:1017-1021` repeats the choice).
- **Check:** wrappers for syscalls that new arches dropped have an `#ifdef SYS_x` with a general-form
  fallback; capability tests name the specific syscall macro, not an arch or kernel version; name
  aliasing lives in one header. A violation is an unconditional legacy syscall number (fails to build
  on arm64 or riscv) or the same aliasing chain repeated at several call sites.
- **Applies when:** targeting a system interface whose names or presence vary by platform, with a
  macro per primitive available.
- **Don't apply when:** a single fixed ABI is guaranteed.
- **Strength:** core
- **Basis:** both (stated in `syscall.h`)
- **Transfer:** any language (normalise platform names in one adapter)

### MUSL-PRT-004: On 32-bit targets with time64 syscalls, use the `_time64` syscall only when it is the native one or the value does not fit 32 bits, fall back on `-ENOSYS`, then clamp the value if it is a timeout or fail with `ENOTSUP` if it is a setting.

- **Rationale:** values that fit still work on old kernels without paying for a failed new syscall;
  values that do not fit cannot go to the old call, so a timeout is clamped (a slightly shorter wait
  is acceptable) while a setting fails (a wrong time is not). The `SYS_x == SYS_x_time64` test folds
  away on 64-bit and time64-only arches.
- **Evidence:**
  - `src/thread/__timedwait.c:8-9` (B): the 2-line `IS32BIT`/`CLAMP` macros; `:18-22` the
    `SYS_futex_time64` attempt, fallback and clamp.
  - `src/signal/setitimer.c:9-13` (B): a value that does not fit gives `-ENOTSUP`.
  - `src/sched/sched_rr_get_interval.c:6-17` (B): the old syscall is used when it is distinct and the
    result widened, with the reason commented at `:7`, `:18-19`.
  - `src/select/select.c:28-36` (D): try time64 only for large values, then `CLAMP`.
  - `src/select/ppoll.c:16-21`, `src/stat/utimensat.c:25-29` (D).
  - `src/time/clock_settime.c:13-19` (F): fallback, then `ENOTSUP` for a value that does not fit;
    `src/time/timer_settime.c:17-24` the same for timers.
  - `src/network/recvmmsg.c:24-32` (G): time64 first, then the legacy call with `CLAMP(s)`.
  - For calls that return a time, the size of the result is not known in advance, so the time64
    call is tried first whenever `time_t` is 64-bit (`src/time/clock_gettime.c:80-83`).
  - Search: the `IS32BIT`/`CLAMP` pair is copied into 18 files across thread, signal, select, mq,
    stat, linux, ipc, time and network (see MUSL-MOD-008).
- **Check:** every wrapper that passes a `time_t` to the kernel has this two-path structure under
  `#ifdef SYS_*_time64` and distinguishes clamping from failing. Violations: silently truncating a
  settable time, or always calling the time64 syscall first for an input value.
- **Applies when:** an ABI transition leaves an old narrow and a new wide entry point side by side.
- **Don't apply when:** only 64-bit targets, or kernels new enough to have the wide call, are
  supported.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-PRT-005: Pass 64-bit offsets and lengths to syscalls only through the per-arch `__SYSCALL_LL_E`, `__SYSCALL_LL_O` or `__SYSCALL_LL_PRW` macros, or an explicit `(long)(x), (long)(x>>32)` split where the kernel defines one.

- **Rationale:** 32-bit ABIs differ in register-pair alignment and argument order for 64-bit values;
  the macros record that per arch, so the wrapper source stays arch-neutral.
- **Evidence:**
  - `src/unistd/ftruncate.c:6`: `__SYSCALL_LL_O(length)`.
  - `src/unistd/pread.c:6`: `__SYSCALL_LL_PRW(ofs)`, defaulted in `src/internal/syscall.h:17-19`.
  - `src/fcntl/posix_fadvise.c:6-14`: comment on arm and powerpc reordering the arguments, and both
    orders written with the macros.
  - `src/linux/fallocate.c:7-8`, `src/linux/sync_file_range.c:8-13`.
  - `src/unistd/preadv.c:8-9`: the kernel's own lo/hi split.
  - `arch/i386/syscall_arch.h:1-3`: one arch's definition.
  - Search: 15 uses in 10 files, all in unistd, fcntl and linux.
- **Check:** grep syscall argument lists for `off_t` or other 64-bit values passed bare. A violation
  is `syscall(SYS_x, fd, off)` with a 64-bit `off` on a 32-bit target.
- **Applies when:** calling a register-based ABI with wide arguments on narrow targets.
- **Don't apply when:** only LP64 targets are supported.
- **Strength:** local
- **Basis:** both (stated in `posix_fadvise.c`)
- **Transfer:** C-specific

### MUSL-PRT-006: When an `f*` syscall returns `EBADF` but `F_GETFD` shows the fd is valid (an `O_PATH` fd on an old kernel), retry through the `/proc/self/fd/N` path built by `__procfdname`.

- **Rationale:** older kernels reject `O_PATH` descriptors in fchmod, fchown, fchdir and fstat.
  Checking validity first means only that case falls back; a truly bad fd still reports `EBADF`.
- **Evidence:**
  - `src/stat/fchmod.c:8-18`: `ret != -EBADF || F_GETFD < 0` returns at once; otherwise the `/proc`
    path.
  - `src/unistd/fchown.c:8-18` and `src/unistd/fchdir.c:8-14`: the same shape.
  - `src/stat/fstatat.c:82-92`: `EBADF` plus a valid fd leads to `fstatat`, then the `/proc` path.
- **Check:** in fd-based wrappers that have a path-based twin, the `EBADF` fallback is gated by an
  `F_GETFD` validity check. A violation is an unconditional `/proc` fallback (which hides a real
  `EBADF`) or none at all.
- **Applies when:** a platform has a path-based workaround for missing fd-based support.
- **Don't apply when:** `/proc` may be absent and that matters more than old-kernel support.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-PRT-007: Use the toolchain features the build requires (`weak`, `hidden`, `alias`, inline asm) unguarded, through short wrapper macros defined once, and guard every other compiler extension (`noinline`, `always_inline`, `__builtin_expect`, `__may_alias__`, `protected`) with a `__GNUC__` test and a working fallback.

- **Rationale:** the required baseline is stated once (in `INSTALL` and the private `features.h`),
  so code can rely on it everywhere; optional hints never break the build on a compiler that lacks
  them.
- **Evidence:**
  - `INSTALL:19-23` (H): prerequisites are a freestanding C99 compiler with "a minimal subset of GNU
    C extensions": inline asm, weak aliases, hidden visibility.
  - `src/include/features.h:6-9` (A): unconditional `weak`, `hidden`, `weak_alias` wrappers.
    `weak_alias(` is used in files across every area (38 stdio, 29 ctype, 26 thread, 12 math,
    12 locale, 6 network files, among others).
  - `src/env/__libc_start_main.c:20-22` (A): `__noinline__` under `#ifdef __GNUC__`;
    `ldso/dynlink.c:311-313` `always_inline` likewise.
  - `src/internal/stdio_impl.h:69-71` (A): `protected` visibility gated on `__PIC__` and a GCC
    version.
  - `src/internal/libm.h:91-97` (A) and `src/math/lrint.c:37-40` (E): `predict_true`/`predict_false`
    with plain fallbacks; `noinline` under `__GNUC__`.
  - `src/stdio/getc.h:4-6` (C): `__noinline__` under `__GNUC__`; `src/string/strlen.c:13-19` the
    may-alias fast path (MUSL-PRT-014).
  - `src/malloc/oldmalloc/malloc.c:18-20` and `src/malloc/calloc.c:11-15` (D): `always_inline` and
    `__may_alias__` under `__GNUC__`.
  - Search: 21 files under `src/` and `ldso/` test `__GNUC__`. Imported mallocng writes the hidden
    attribute out in full (`src/malloc/mallocng/meta.h:9`) instead of using `hidden`; it is baseline,
    so still unguarded.
- **Check:** every `__attribute__` or `__builtin_` outside the declared baseline sits inside a
  compiler test with a fallback. A violation is a bare `__builtin_expect` or
  `__attribute__((noinline))` in portable code, or a guard around a baseline feature (which hides a
  broken toolchain instead of failing).
- **Applies when:** code must build with more than one compiler but can name a minimum feature set.
- **Don't apply when:** a single compiler is mandated.
- **Strength:** core
- **Basis:** both (baseline stated in `INSTALL`)
- **Transfer:** C-family

### MUSL-PRT-008: Keep build configuration out of the source: configure writes only make variables (`config.mak`), there is no `config.h` and no `HAVE_*` macro, and the only `-D` flags it adds name a specific compiler defect.

- **Rationale:** the library targets one known interface (Linux syscalls plus C99), so there is
  nothing to detect about the platform; every source file compiles the same way on every build, and
  only compiler defects may change a code path, each under a self-describing `BROKEN_*` name.
- **Evidence:**
  - `configure:798-833`: the whole output is `config.mak` assignments (`ARCH`, `CC`, `CFLAGS_AUTO`,
    `MALLOC_DIR`, ...).
  - `configure:640`, `:666`, `:685`, `:717`: `-DBROKEN_EBX_ASM`, `-DBROKEN_VFP_ASM`,
    `-DBROKEN_LOONGARCH_FCSR_ASM`, `-DBROKEN_PPC_D_ASM`, the only `-D` flags written to
    `CFLAGS_AUTO`; `configure:384` defines away `__may_alias__` for a compiler that rejects it.
  - `arch/i386/syscall_arch.h:39`: `#if !defined(__PIC__) || !defined(BROKEN_EBX_ASM)`, one in use.
  - `Makefile:7-8`: "Use config.mak to override any of the following variables. Do not make changes
    here."
  - Search: 0 `HAVE_[A-Z]` macros and 0 `config.h` references in src/, ldso/ and include/.
- **Check:** look for a generated `config.h`, `HAVE_FOO` conditionals in source, or configure
  probing for library functions. Workaround macros should name the defect, not a feature.
- **Applies when:** the target platform interface is fixed and known in advance.
- **Don't apply when:** the code really must adapt to platforms with different feature sets (a
  portable application on many OSes).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-PRT-009: Compile the library as freestanding C99 against only its own headers (`-std=c99 -ffreestanding -nostdinc`), with its private headers first on the include path.

- **Rationale:** the host's libc headers never leak into the build, the compiler cannot assume host
  builtins, and the library is built with exactly the declarations it ships.
- **Evidence:**
  - `Makefile:47`: `CFLAGS_C99FSE = -std=c99 -ffreestanding -nostdinc`.
  - `Makefile:50`: `-D_XOPEN_SOURCE=700` and `-I` for arch, generic, src/include, src/internal,
    obj/include and include only.
  - `configure:350-353`: each flag probed with `tryflag`, falling back to `-fno-builtin` when
    `-ffreestanding` is missing.
  - `INSTALL:19-23`: the stated prerequisite is a freestanding C99 compiler.
- **Check:** a system library built with the host's default include path, or without a
  standard-version flag, does not follow the rule.
- **Applies when:** building a runtime or libc-level component whose own headers must be the only
  ones seen.
- **Don't apply when:** building ordinary application code meant to use the host's headers.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### MUSL-PRT-010: Probe every optional compiler and linker flag in configure with a tiny compile (`tryflag`/`tryldflag`), after first making unknown flags hard errors so a probe cannot pass falsely.

- **Rationale:** the build adapts to GCC, Clang and other compilers without a version list, and
  turning unknown-option warnings into errors first stops a compiler that silently ignores a flag
  from passing the probe.
- **Evidence:**
  - `configure:86-98`: `tryflag` compiles `typedef int x;` with the candidate flag and appends it on
    success.
  - `configure:259-263`: `-Werror=unknown-warning-option`, `-Werror=unused-command-line-argument`
    and `-Werror=ignored-optimization-argument` are probed into `CFLAGS_TRY`/`LDFLAGS_TRY` first.
  - `configure:396-399`: `-fno-stack-protector` probed, with the comment that not finding it "is not
    an error".
  - `configure:71-84`: `trycppif` tests compiler predefines by making `#error` fire.
  - Search: 63 `tryflag`/`tryldflag` calls; no `CFLAGS` variable is assigned a flag outside a probe
    except the defect `-D`s listed under MUSL-PRT-008.
- **Check:** look for configure logic that chooses flags by compiler name or version, or that adds
  flags without checking they are accepted.
- **Applies when:** the build must work across several compilers and versions.
- **Don't apply when:** the toolchain is pinned.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-PRT-011: In the maths library, choose arch fast paths at compile time from compiler-predefined ISA macros, and do no runtime CPU dispatch.

- **Rationale:** there are no ifunc or hwcap lookups on the maths hot path; the binary is exactly as
  fast as its compile target, and static linking stays simple.
- **Evidence:**
  - `src/math/x86_64/fma.c:3`, `:11`: `#if __FMA__` / `#elif __FMA4__`.
  - `src/math/riscv64/fma.c:3`: `#if __riscv_flen >= 64`.
  - `src/math/s390x/rint.c:3`: `#if defined(__HTM__) || __ARCH__ >= 9`.
  - `src/math/arm/sqrt.c:3`: `__ARM_PCS_VFP` and `__ARM_FP&8`.
  - Search: no `cpuid`, `ifunc`, `getauxval` or `hwcap` in `src/math`.
  - Scope: libm only; elsewhere musl does check hardware at run time when the compile target leaves a
    feature open (`src/fenv/i386/fenv.s:1`, `:9-11` consults `__hwcap` for SSE state;
    `src/thread/arm/__set_thread_area.c:29-49` picks atomics by `__hwcap` and `AT_PLATFORM` on
    pre-v7 builds).
- **Check:** grep maths code for runtime CPU feature probes; per-arch maths files select their asm
  with `#if` on ISA macros and fall back to the generic C file otherwise.
- **Applies when:** startup simplicity and static linking matter more than one binary that is optimal
  on every CPU.
- **Don't apply when:** a single distributed binary must use newer ISA features where they exist.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-PRT-012: Make each long double source a three-way `#if` on the format: a one-line call to the double function when long double is double, then the ld80 and ld128 versions (one shared branch when the code allows).

- **Rationale:** arches where long double is double get the double code with no duplication, and the
  selection tests the type's properties, not arch names.
- **Evidence:**
  - `src/math/expl.c:70-75`: `#if LDBL_MANT_DIG == 53 && LDBL_MAX_EXP == 1024` then `return exp(x);`,
    then the ld80 branch.
  - `src/math/sinl.c:3-9`: the wrapper, then one shared `(64 || 113)` branch.
  - `src/math/nextafterl.c:3-9`, `:44-45`: separate ld80 and ld128 branches.
  - `src/complex/cabsl.c:3-8`: the same in complex.
  - Search: 56 of the 68 `src/math/*l.c` files have the `== 53` wrapper branch; the others are pure
    wrappers (`src/math/ldexpl.c:3-6`) or kernels used only for wider formats (`src/math/__sinl.c:17`).
- **Check:** wider-precision variants defer to the narrower function when the types coincide, and
  select by type properties rather than `#ifdef __arm__`.
- **Applies when:** a type's width differs across platforms.
- **Don't apply when:** the type is fixed-width everywhere.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-PRT-013: Give FPU-less and soft-float targets do-nothing fenv functions that report success and `FE_TONEAREST`, and in generic code never assume an optional `FE_*` macro is defined: guard each use with `#ifdef`.

- **Rationale:** programs that use `<fenv.h>` still link and run, and with no hardware flags "no
  exception raised, round to nearest" is the true state. C lets an implementation omit any rounding
  mode or exception macro it does not support, and musl's soft-float targets do.
- **Evidence:**
  - `src/fenv/fenv.c:3`: "Dummy functions for archs lacking fenv implementation"; `:20-23`
    `fegetround` returns `FE_TONEAREST`.
  - `src/fenv/mips/fenv-sf.c:1-2`, `src/fenv/loongarch64/fenv-sf.c:1-2`, `src/fenv/arm/fenv.c:1-2`:
    soft-float builds include the dummies.
  - `src/fenv/fesetround.c:11-19` and `src/fenv/__flt_rounds.c:7-16`: each optional rounding mode
    under its own `#ifdef`.
  - `src/math/fmaf.c:60`: `#if defined(FE_INEXACT) && defined(FE_UNDERFLOW)`.
  - `src/math/lrint.c:29`: `#if LONG_MAX < 1U<<53 && defined(FE_INEXACT)`.
- **Check:** every target build exports the full fenv API (a link failure on a soft-float build is a
  violation), and generic sources use `FE_DOWNWARD`, `FE_INEXACT` and the like only under `#ifdef`.
- **Applies when:** an API must exist on hardware without the feature behind it, or code is written
  against optional platform constants.
- **Don't apply when:** silently doing nothing would hide a real failure (fenv calls are advisory,
  which is why it is safe here), or in arch-specific files where the macros are known to exist.
- **Strength:** local
- **Basis:** both (the dummies are stated in `fenv.c`)
- **Transfer:** any language

### MUSL-PRT-014: Put every type-punned word access behind `#ifdef __GNUC__` with a `__may_alias__` typedef, and keep a plain byte loop after it that is correct on its own.

- **Rationale:** word-at-a-time access breaks C's aliasing rules unless the compiler is told
  otherwise; without the GNU attribute the code falls back to the portable loop, so it is never
  undefined on any compiler.
- **Evidence:**
  - `src/string/strlen.c:13-20`: the word loop inside `#ifdef __GNUC__`, then `for (; *s; s++);`.
  - `src/string/memset.c:36-38` and `:84-86`: may-alias types, and the `#else` "Pure C fallback with
    no aliasing violations".
  - `src/string/memmove.c:4-5`, `:18-27`: the word copy under the guard, then the byte loop.
  - `src/multibyte/mbsrtowcs.c:41-49`: a 4-byte ASCII skip under the guard.
  - `src/malloc/calloc.c:11-15` (D): the same guard with an `unsigned char` fallback type.
  - Search: all 14 `__may_alias__` uses in 12 files under src/ sit inside `#ifdef __GNUC__`;
    `configure:371-384` defines the attribute away for a compiler that claims GNU C but rejects it.
- **Check:** grep pointer casts between unrelated object types (`*(size_t *)p`, `*(uint32_t *)p`). A
  violation is such a cast without a may-alias type, or one not guarded by a compiler check with a
  byte fallback.
- **Applies when:** you need word-at-a-time speed in portable C.
- **Don't apply when:** `memcpy` into a local (which compilers fold) or a SIMD intrinsic layer will do.
- **Strength:** local
- **Basis:** both (stated in `memset.c`)
- **Transfer:** C-specific

## INV: Invariants and assertions

### MUSL-INV-001: Never use `assert` in library code: state invariants, preconditions and safety arguments as comments where they hold, and compile out the asserts in imported code.

- **Rationale:** library code runs in every process and must not abort it on a debug check, print, or behave differently with and without `NDEBUG`. The comment tells a maintainer which caller contract keeps the code safe. Imported code keeps its asserts as documentation of its authors' assumptions, disabled by the shim.
- **Evidence:**
  - Search: `assert(` appears in `src/` and `ldso/` only in `src/malloc/mallocng/*` (where `assert` is redefined to `a_crash`, see MUSL-INV-002) and in the imported TRE files `src/regex/regcomp.c` and `src/regex/regexec.c`.
  - `src/regex/tre.h:38`: `#define NDEBUG`, included before `<assert.h>` in `src/regex/regexec.c:41-43` and `src/regex/regcomp.c:39-41`.
  - `src/thread/__lock.c:30`, `:47`: `// assertion: current >= 0` and `/* assertion: current > 0, ... */` as comments.
  - `src/thread/pthread_once.c:29`: "If this fails, so will __wait." explains an ignored CAS result.
  - `src/stdio/__uflow.c:3-4`: "assumes it will never be called if there is already data buffered".
  - `src/stdlib/qsort.c:67`: "shl() and shr() need n > 0".
  - `src/stdlib/wcstol.c:9-11`: the read function "knows: len will always be 1".
  - `src/multibyte/mbsnrtowcs.c:51`: "safe - this loop runs fewer than sizeof(wbuf)/8 times".
  - `src/stdio/setvbuf.c:3-7`: why no locking is needed.
  - `src/network/res_msend.c:75-77`: the internal contract (asize at least 512, small nqueries for a VLA) stated above the function; `src/network/dn_expand.c:12`: "loop invariants: p<end, dest<dend".
- **Check:** grep for `assert(`. Each hit must be in imported code whose build forces `NDEBUG`, or in code where `assert` is redefined to a release-mode trap. In hot or unsafe-looking code, look for a guard or a comment giving the invariant. Violations: a live assert in shipped library code; an assert checking caller input; unchecked pointer arithmetic with neither guard nor comment.
- **Applies when:** library code embedded in other people's processes, with controlled internal caller contracts.
- **Don't apply when:** application or test builds where aborting on a broken invariant is wanted; inputs from untrusted callers, which need real checks.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-INV-002: Keep a cheap release-mode check for conditions that should be impossible, label it as a guard, and when it fires with no safe way to report (heap corruption, undefined-behaviour misuse, failed "cannot fail" setup), crash at once with `a_crash()`; end every no-return path in a construct that cannot return.

- **Rationale:** if a buffer size or caller changes later, the guard prevents an overflow, and the label stops a reviewer from treating it as live logic or deleting it. Where state is corrupt or nothing exists yet to report through (early startup, a tripped stack protector, a corrupted heap), a single trap instruction is the smallest safe response: no message, no handler, no unwinding over corrupt state. `_Noreturn` is a promise to the compiler, so a "cannot fail" call that returns must not fall off the end.
- **Evidence:**
  - `src/internal/atomic.h:246-252`: generic `a_crash` (write to address 0); `arch/x86_64/atomic_arch.h:105-109`: `hlt`.
  - `src/env/__init_tls.c:148-150`: "Failure to initialize thread pointer is always fatal." then `a_crash()`; `:141-143` explains why an mmap error is not checked (dereference crashes anyway).
  - `src/env/__libc_start_main.c:52`, `:54-55`: poll or `/dev/null` reopen failure in secure mode crashes. `src/env/__stack_chk_fail.c:24-27`: just `a_crash()`. `src/exit/exit.c:39-40`: recursive `exit` from the same thread crashes.
  - `ldso/dynlink.c:1038`, `:1751`, `:1783-1785`, `:2040-2042`: pre-runtime allocation failure, too many addends, TLS setup failure, and a TLS layout self-check ("Then check, just to be safe") crash.
  - `src/thread/pthread_join.c:17`: joining a detached thread crashes.
  - `src/malloc/mallocng/glue.h:29-34`: `assert(x)` becomes `a_crash()` unless `USE_REAL_ASSERT`; `src/malloc/mallocng/meta.h:131-155`: a dozen checks on every lookup.
  - `src/malloc/oldmalloc/malloc.c:372-373` ("Crash on realloc of freed chunk"), `:390-391`, `:438-439` ("Crash on corrupted footer"), `:502-503` ("Crash on double free").
  - `src/time/asctime_r.c:16-23`: crashes rather than overflow, with the reason commented.
  - Guards that take an existing error path: `src/locale/iconv.c:548-551` ("This failure condition should be unreachable, but is included to prevent decoder bugs from translating into advancement outside the output buffer range"); `src/network/lookup_name.c:208-209` ("This can never happen; the caller already checked length."); `src/network/resolvconf.c:78-79`.
  - No-return paths: `src/exit/_Exit.c:6-7` (`for (;;) __syscall(SYS_exit, ec);`), `src/exit/abort.c:26-29` ("Beyond this point should be unreachable." then `a_crash(); raise(SIGKILL); _Exit(127);`), `src/exit/exit.c:41`, `ldso/dynlink.c:2073-2074` (`CRTJMP(...); for(;;);`).
  - Search: `a_crash()` is called in 12 files across `src/` and `ldso/`.
- **Check:** in memory-safety-critical, early-init and security-check code, invariant checks must survive `NDEBUG`, carry a comment saying they are guards, and on failure either take an existing error return or trap immediately. Every `_Noreturn` function and jump-to-entry ends in an unconditional non-returning construct. Violations: checks compiled out in release; failure handling that logs, unwinds or calls user hooks on corrupt state; an unexplained redundant check, or removal of a guard because "callers never do that"; a no-return function whose last statement is a call that could return.
- **Applies when:** continuing after a detected invariant breach is exploitable, or nothing exists to report through.
- **Don't apply when:** the caller can recover and the invariant is not security-relevant; elsewhere in a library, return errors.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-INV-003: Check contracts at compile time: `#error` for a missing mandatory primitive or an unsupported setting, negative-array-size typedefs for size assumptions, and configure-time compile tests that refuse a toolchain with the wrong ABI or floating-point semantics.

- **Rationale:** a port that forgets `a_cas`, a pointer-as-int fallback on a 64-bit target, a wrong `long double` format, single-precision `double` or `-ffast-math` would otherwise produce a library that builds and then misbehaves. Stopping the build is cheaper than any runtime check, and an unsupported feature becomes an explicit, searchable switch.
- **Evidence:**
  - `src/internal/atomic.h:102-104`: `#error missing definition of a_cas`.
  - `src/internal/atomic.h:228-229`: `typedef char a_cas_p_undefined_but_pointer_not_32bit[... ? 1 : -1];` guards the 32-bit-only `a_cas_p` fallback.
  - `src/internal/libm.h:59`, `src/internal/floatscan.c:31`, `src/math/sqrtl.c:258`: `#error` on an unsupported long double format.
  - `src/internal/libm.h:64-72`: `WANT_SNAN 0`, `#error SNaN is unsupported` if enabled, and `issignaling_inline` stubs; `src/math/pow.c:273`, `:275` and `src/math/powf.c:137`, `:139` keep the hooks where support would matter.
  - `configure:770-781`: `typedef char ldcheck[(...)*2-1];` against the library's own `float.h`, then `fail "...unsupported long double type"`.
  - `configure:744-750`: `typedef char dblcheck[(int)sizeof(double)-5];` rejects single-precision double.
  - `configure:788-791`: `__FAST_MATH__` makes configure fail ("compiler has broken floating point").
  - `configure:725-728`: unsupported powerpc64 ABIs are refused.
- **Check:** for each fallback or code path that holds only under some platform or toolchain assumption, look for a build-time assertion of it. Violations: a fallback that compiles but is wrong on some targets; an unsupported standard feature left silent.
- **Applies when:** generic code depends on type sizes, float formats or arch-supplied primitives that a port or toolchain can get wrong.
- **Don't apply when:** the assumption can only be checked at run time.
- **Strength:** core
- **Basis:** both
- **Transfer:** C-family

### MUSL-INV-004: Keep every maths function correct in every rounding mode and preserve the sign of zero on every path, with a comment where directed rounding or the sign of zero is handled.

- **Rationale:** musl builds with `-frounding-math` and promises correct results under `fesetround`; reduction tricks and `x + toint - toint` can be off by one in directed modes, and directed rounding can flip the sign of an exact-zero result. IEEE 754 and C Annex F/G specify results for ±0.
- **Evidence:**
  - `src/internal/libm.h:62-63`: "Support non-nearest rounding mode", `#define WANT_ROUNDING 1`; `configure:356`: `-frounding-math`.
  - `src/math/__rem_pio2.c:126-137`, `src/math/__rem_pio2f.c:58-67`, `src/math/__rem_pio2l.c:86-97`: "Matters with directed rounding", then a corrective `n--`/`n++`.
  - `src/math/floor.c:23`, `src/math/ceill.c:25`: "special case because of non-nearest rounding modes".
  - `src/math/fmaf.c:54`: the double result is used when `fegetround() != FE_TONEAREST`.
  - `src/math/log.c:41-43`: "Fix sign of zero with downward rounding when x==1". `src/math/exp.c:56-58`: "Avoid -0.0 with downward rounding".
  - `src/math/rint.c:25-26`: `return s ? -0.0 : 0;`. `src/math/ceill.c:28`: `-0.0` for small negative inputs.
  - `src/math/i386/acos.s:13`: "fix sign of zero (matters in downward rounding mode)".
  - `src/complex/cproj.c:6`: `copysign(0.0, cimag(z))`. `src/math/__sin.c:20-21`: callers must return `sin(-0) = -0`.
- **Check:** every rounding or reduction trick has a correction or guard for directed modes; results for +0, -0 and exact-zero cases match the specification. Violations: code right only under round-to-nearest with no comment; `x - y` returning +0 where -0 is required.
- **Applies when:** the library exposes `fesetround` or IEEE signed-zero semantics are part of the contract.
- **Don't apply when:** the code base fixes the rounding mode by policy, or treats ±0 as the same.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

### MUSL-INV-005: Make warnings that flag constraint violations or real type errors hard errors, and keep purely stylistic warnings optional and non-fatal.

- **Rationale:** an implicit declaration or a pointer/integer mix-up is a bug the compiler accepts only for legacy reasons, so the build should fail on it. Style warnings vary by compiler version, and making them fatal would break builds for no gain in correctness.
- **Evidence:**
  - `configure:541-554`: comment ("Even with -std=c99, gcc accepts some constructs which are constraint violations ... especially implicit function declarations, which are a dangerous programming error"), then 8 `tryflag CFLAGS_AUTO -Werror=...` lines.
  - `configure:563-575`: style warnings (`-Wunused-variable` and others) added only when `warnings` is enabled, never as `-Werror`.
  - `configure:33`: `--disable-warnings` controls only that optional set.
- **Check:** look for a build that is `-Werror` across the board or has no forced errors at all; check specifically whether implicit function declarations can get through.
- **Applies when:** building C with compilers that still accept pre-C99 constructs.
- **Don't apply when:** the language or compiler already rejects these constructs by default.
- **Strength:** local
- **Basis:** stated
- **Transfer:** C-family

## CTL: Function shape and control flow

### MUSL-CTL-001: Route shared exits through forward `goto` to named tail labels: cleanup that releases exactly what was acquired, error labels that set `errno` once and fall through to the general cleanup, and shared tails inside dispatch switches, with error-only tails in an `if (0) { ... }` block after the normal path.

- **Rationale:** cleanup and the error report exist once per function, the main path reads straight
  through, and the label name says why control arrived. Lock, signal-mask and cancel-state
  restoration cannot be forgotten on one path. In a large dispatch switch, dozens of cases share three
  or four output paths without helpers or repeated code.
- **Evidence:**
  - `ldso/dynlink.c:863-868`: `noexec:` sets `errno = ENOEXEC` and falls into `error:`, which unmaps
    and frees; jumps at `:706`, `:754`. `ldso/dynlink.c:2121`, `:2162` jump to `end:` at `:2212` in
    `dlopen`.
  - `src/env/putenv.c:24`, `:27`: both allocation failures `goto oom`; `:36-38` frees and returns -1.
  - `src/thread/sem_open.c:81`, `:99`, `:102` jump to `fail:` at `:160-165` (restore cancel state,
    release the reserved slot). `src/thread/pthread_create.c:296` jumps to `:391-393`.
  - `src/aio/aio.c:107-113`: each allocation failure `goto out`; `:125-128` unlocks the map and
    restores the signal mask.
  - `src/process/posix_spawn.c:71` jumps to `fail:` at `:157-165`.
  - `src/misc/openpty.c:21`, `:26` jump to `fail:` at `:36-39` (close, restore cancel state).
  - `src/stdio/vfscanf.c:324-336`: `if (0) { fmt_fail: alloc_fail: input_fail: ... match_fail: free }`
    before the shared `FUNLOCK` and return. `src/stdio/freopen.c:48-52`: `fail2:` then `fail:`,
    releasing in reverse order. `src/string/stpncpy.c:18`, `:26`: `goto tail` to the shared zero-fill.
  - `src/stdio/vfprintf.c:656-661`: `inval:` sets `EINVAL`, `overflow:` sets `EOVERFLOW`.
    `src/multibyte/mbrtowc.c:47-50`: `ilseq:` resets state and sets `EILSEQ`.
  - `src/locale/iconv.c:681-695`: `ilseq`, `toobig`, `starved` set `err`, then `end:` sets `errno`
    once and restores the thread locale. `src/passwd/getpw_a.c:133-141`: `cleanup_f:` closes and
    `goto done`, which restores cancel state and sets errno. `src/time/mktime.c:25-27`: `error:` sets
    `EOVERFLOW`.
  - Shared switch tails: `src/time/strftime.c:195-213` (`number:`, `nl_strcat:`, `string:`,
    `nl_strftime:`, `recu_strftime:`); `src/time/strptime.c:224-259` (`numeric_range:`,
    `numeric_digits:`, `symbolic_range:` inside the switch, all `goto update`);
    `src/locale/iconv.c:271-277` (`if (0) { case UTF_32BE: ... }`).
  - `src/network/res_msend.c:276` jumps to `out:` at `:310-311` (`pthread_cleanup_pop(1)` closes
    sockets). `src/network/if_nameindex.c:94` jumps to `err:` at `:109-113`.
    `src/network/ns_parse.c:155-160`: `bad:` and `size:` set errno once.
  - `src/regex/regcomp.c:2680-2687`: `ERROR_EXIT` sets the code and jumps to `error_exit:` at
    `:2889-2900`, which frees everything (imported TRE code, same shape).
  - Exception: backward `goto` appears only for tight loops, e.g. `src/multibyte/mbrtowc.c:32`, `:41`
    (`loop:`).
- **Check:** in a function with more than one failure exit or several acquired resources, the
  cleanup and errno assignment should appear once, at labels reached by forward `goto`. Violations:
  the same unlock/free/restore sequence copied before several returns, a return path that skips a
  release, labels that skip needed cleanup, or a backward `goto` outside a tight loop. In a large
  switch, cases that repeat the same tail code instead of jumping to it are a violation.
- **Applies when:** C functions own several resources, locks or saved states, or have several error
  kinds; table-like dispatch over many cases.
- **Don't apply when:** the language has RAII, `defer` or `finally`, or there is nothing to clean
  up.
- **Strength:** core (verified in A ldso/env, B thread/aio/process, C stdio/string/multibyte, D misc,
  F locale/passwd/time, G network/regex; map: core)
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-CTL-002: Write scanning loops as `for` statements with an empty body, where the condition does the test and the increment does the step.

- **Rationale:** the whole loop, with its stop condition, fits on one line, and the postcondition
  (`*s == 0`, or found, or count reached) is plain to see.
- **Evidence:**
  - `src/string/strlen.c:17`, `:20`: `for (w = ...; !HASZERO(*w); w++);` and `for (; *s; s++);`.
  - `src/string/memcmp.c:6`, `src/string/strcmp.c:5`: compare loops with empty bodies.
  - `src/stdio/fwrite.c:14`: back-scan for the last newline. `src/stdio/vfprintf.c:457-458`: scan to
    the next `%` and over `%%` pairs.
  - `src/ctype/wcswidth.c:6`, `src/stdlib/qsort.c:173`.
  - `ldso/dynlink.c:1359-1360`: skip separators, then scan a path element. `ldso/dynlink.c:1711`:
    walk to the end of `envp`.
  - `src/thread/sem_open.c:146`, `:172`: linear search of `semtab`.
    `src/process/execl.c:9`: count the varargs.
  - `src/network/freeaddrinfo.c:10`, `src/time/strptime.c:106`, `src/unistd/gethostname.c:10`.
  - Search: 162 empty-body `for` loops (excluding `for(;;);`) across 22 folders of `src/` and `ldso/`,
    against 32 single-statement `while (...) p++;`-style loops (e.g. `ldso/dynlink.c:373`,
    `src/misc/realpath.c:10`).
- **Check:** this is a style rule. In code that otherwise follows it, a `while` or `for` whose body
  only advances a pointer or counter is a violation.
- **Applies when:** pointer-walking or counting code in C-like languages.
- **Don't apply when:** team style forbids empty bodies, or the condition's side effects make the
  one-line form hard to read.
- **Strength:** core (verified in C string/stdio/ctype, A ldso, B thread/process, D unistd, F time,
  G network; map: core?)
- **Basis:** practised
- **Transfer:** C-family

### MUSL-CTL-003: Dispatch on the argument-reduction quadrant with `switch (n&3)`, writing the last case as `default:`.

- **Rationale:** the four cases are clear at a glance, and `default` lets the compiler see that every
  value is covered, so there is no missing-return warning.
- **Evidence:**
  - `src/math/sin.c:71-77`: `case 0..2`, then `default: return -__cos(...)`.
  - `src/math/sinf.c:69-75`: the same for float.
  - `src/math/sinl.c:29-39`: `case 3: default:`.
  - Search: all 9 `switch (n&3)` / `switch (n & 3)` statements in `src/math` (sin, cos, sincos and
    their f/l forms) have a `default:` label.
- **Check:** a switch over a masked value covers every value and has a `default`. A violation is a
  switch listing every case with no `default`, followed by an unreachable return.
- **Applies when:** dispatching on a small masked integer.
- **Don't apply when:** the cases are open-ended.
- **Strength:** local (E math; map: local)
- **Basis:** practised
- **Transfer:** any language

## STA: State and reentrancy

### MUSL-STA-001: Keep process-wide libc state in one hidden struct reached through the `libc.x` macro, and fill it once at startup.

- **Rationale:** one place lists every process-wide fact the runtime depends on (thread capability, whether
  threads exist, secure mode, the aux vector, TLS layout, page size, the global locale). Static startup and the
  dynamic linker fill the same struct, and every module reads the same fields instead of keeping its own copy.
- **Evidence:**
  - `src/internal/libc.h:20-38`: `struct __libc` with `can_do_threads`, `threaded`, `secure`, `need_locks`,
    `auxv`, TLS fields, `page_size`, `global_locale`; `extern hidden struct __libc __libc; #define libc __libc`;
    `PAGE_SIZE` maps to `libc.page_size` (`:33-35`).
  - `src/env/__libc_start_main.c:28,32,56`: static startup sets `libc.auxv`, `libc.page_size`, `libc.secure`.
  - `src/env/__init_tls.c:20,23,110-111,124-125`: `can_do_threads`, the thread's locale set to
    `&libc.global_locale`, TLS fields.
  - `ldso/dynlink.c:1637-1639,1780-1782,1816-1818`: the dynamic linker fills the same fields.
  - Readers in other areas: `src/thread/pthread_create.c:147,250` (`threads_minus_1`, `threaded`);
    `src/malloc/oldmalloc/malloc.c:32,143` and `src/malloc/mallocng/glue.h:47,57` (`need_locks`, `auxv`);
    `src/misc/getauxval.c:7-8` (`auxv`, `secure`); `src/locale/setlocale.c:43` (`global_locale`);
    `src/time/__tz.c:174` (`secure`); `src/stdio/__fdopen.c:55` (`threaded`); `src/conf/sysconf.c:197` (via
    `PAGE_SIZE`). A search finds `libc.` field uses in env, internal, ldso, locale, malloc, misc, process, signal,
    stdio, thread and time.
- **Check:** look for process-wide runtime facts kept in file-level globals of their own. Compliant code adds a
  field to the one context struct. Violation: a new capability or mode flag defined as a separate global that
  several modules read.
- **Applies when:** a runtime has a small set of process-wide facts that initialisation fills and many modules
  read.
- **Don't apply when:** the state belongs to one module and is never read outside it; keep it file-static there.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### MUSL-STA-002: Keep per-thread state (errno, locale, cancellation, dlerror, h_errno) as fields of the thread descriptor reached through the thread pointer, and act on another thread's kernel id only under that thread's `killlock`.

- **Rationale:** libc itself needs no compiler TLS model, there is one descriptor per thread, and the accessor
  is declared `const` so the compiler can hoist the address. Kernel tids are reused after a thread exits, so
  checking `tid != 0` and issuing the syscall under `killlock` (which the exiting thread takes before zeroing
  `tid`) means a signal or scheduling call can never hit an unrelated thread.
- **Evidence:**
  - `src/internal/pthread_impl.h:35-59`: `errno_val`, `cancel`, `canceldisable`, `tsd`, `h_errno_val`, `locale`,
    `killlock[1]`, `dlerror_buf` as plain descriptor fields.
  - `src/errno/__errno_location.c:4-7` returns `&__pthread_self()->errno_val`; `src/include/errno.h:6-12`
    declares `__attribute__((const)) hidden int *___errno_location(void)` and redefines `errno` over it.
  - `src/internal/locale_impl.h:40-42`: `CURRENT_LOCALE` and `CURRENT_UTF8` read `__pthread_self()->locale`.
  - `src/network/h_errno.c:10`: `&__pthread_self()->h_errno_val`; `src/ldso/dlerror.c:18`:
    `self->dlerror_buf`.
  - `arch/x86_64/pthread_arch.h:1-6`: `__get_tp()` is a per-arch inline reading the thread pointer.
  - `src/thread/pthread_create.c:86-91,110-118`: commented `killlock` protocol; `tid = 0` before release.
  - `src/thread/pthread_kill.c:12-15`, `src/thread/pthread_setschedparam.c:9-11`,
    `src/thread/pthread_getschedparam.c:9-18`, `src/thread/pthread_setschedprio.c:9-11`: `!t->tid ? ESRCH : ...`
    under `LOCK(t->killlock)`.
  - Search: no `__thread` or `_Thread_local` anywhere under `src/` or `ldso/`; `__pthread_self()` /
    `CURRENT_LOCALE` users span thread, errno, env, locale, stdio, network, time, process, aio, linux.
- **Check:** runtime state that differs per thread must be a descriptor field read through the one accessor;
  every use of another thread's tid must sit between `LOCK(t->killlock)` and `UNLOCK`, after a `tid` test.
  Violation: a `__thread` variable inside the library, or a syscall on `t->tid` without the lock. Known
  exception in this tree: `src/sched/affinity.c:14,32` (`pthread_setaffinity_np`/`getaffinity_np`) use
  `td->tid` unlocked.
- **Applies when:** implementing a runtime that owns its thread descriptor, or any handle that refers to an OS
  resource whose ids are recycled.
- **Don't apply when:** application code (use the language's thread-local storage), or ids are never reused.
- **Strength:** core
- **Basis:** both (comments at `src/thread/pthread_create.c:86-90,110-116`)
- **Transfer:** C-family

### MUSL-STA-003: When a helper without a locale parameter must run under a fixed encoding or a stream's bound locale, swap the thread's locale pointer for the call and restore it on every exit path; where an `_l` variant exists, pass the locale instead.

- **Rationale:** the multibyte converters (`wctomb`, `wcrtomb`, `mbrtowc`) read the thread's locale. A stream's
  encoding is fixed when its orientation is set, and `iconv` needs UTF-8 regardless of the caller, so the
  pointer is swapped briefly rather than adding locale parameters to every converter. Because the pointer is
  per-thread, the swap needs no lock.
- **Evidence:**
  - `src/locale/uselocale.c:7-11`: the current locale is just `self->locale`.
  - `src/locale/iconv.c:246,250,679,694`: swap to `UTF8_LOCALE`, restored on the normal return and on the
    shared error tail.
  - `src/stdio/fgetwc.c:50-54`, `src/stdio/fputwc.c:11,14,28`: swap to `f->locale` around the worker.
  - `src/stdio/fputws.c:9,14,19,25` and `src/stdio/ungetwc.c:12,17,23,33`: restored before each return,
    including early failures.
  - `src/stdio/fwide.c:9-10`: the stream's locale is bound once, on first orientation.
  - Contrast, the `_l` route: `src/time/asctime_r.c:10-11` passes `C_LOCALE` to `__nl_langinfo_l`;
    `src/time/strftime.c:284`, `src/locale/strcoll.c:12` pass `CURRENT_LOCALE` to their `_l` cores.
  - Search: `ploc = &CURRENT_LOCALE` appears in exactly five files (iconv.c and four stdio files).
- **Check:** every function that assigns `*ploc` must restore `loc` before each `return`. Violation: an early
  return that leaves the thread in the stream's or UTF-8 locale, or a swap where an `_l` function could take the
  locale directly.
- **Applies when:** reusing ambient-setting helpers internally for an object whose interpretation must not change
  after creation.
- **Don't apply when:** the helpers already take the setting as a parameter, or the ambient setting is shared
  between threads (a swap would then need a lock).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-STA-004: Declare each internal lock word as `volatile int name[1]`, take it with `LOCK(name)`/`UNLOCK(name)`, and guard each module's mutable global state with one file-static lock.

- **Rationale:** the array form lets the bare name act as the pointer `LOCK` takes, without `&` at call sites,
  and stops the word being copied by value. One lock per module keeps the lock order simple and lets `fork`
  find every lock (MUSL-STA-005).
- **Evidence:**
  - `src/internal/lock.h:4-7`: `LOCK(x)`/`UNLOCK(x)` take a `volatile int *`.
  - `src/exit/atexit.c:24`, `src/exit/at_quick_exit.c:10`, `src/exit/exit.c:37`, `src/exit/abort_lock.c:3`:
    `[1]` locks in exit.
  - `src/thread/sem_open.c:27`, `src/thread/pthread_atfork.c:18`: thread.
  - `src/stdio/ofl.c:6`: the open-file-list lock.
  - `src/malloc/lite_malloc.c:35`, `src/misc/syslog.c:16`: malloc and misc.
  - `src/prng/random.c:26`, `src/time/__tz.c:38`, `src/locale/dcngettext.c:43`, `src/locale/locale_map.c:31`:
    prng, time, locale.
  - Per-object locks in the same form: `src/dirent/__dirent.h:7`, `src/network/lookup.h:16`,
    `src/internal/pthread_impl.h:58` (`killlock`).
  - Search: 16 `volatile int x[1]` lock declarations under `src/` outside `pthread_impl.h`.
- **Check:** new internal locks use the `[1]` form and the `LOCK`/`UNLOCK` macros; a module's globals are written
  only under its one lock. Violation: `static int lock;` with `&lock` at call sites, or one module's globals
  guarded by several ad-hoc locks. Deliberate exceptions with their own protocols: `src/thread/vmlock.c:4`
  (`vmlock[2]`, a count plus waiters), `src/env/__init_tls.c:12` (`__thread_list_lock`, a plain int that is also
  the kernel's exit futex), and the FILE lock (a plain int holding the owner tid, `src/stdio/__lockfile.c:6-9`).
- **Applies when:** a C library uses its own lightweight locks.
- **Don't apply when:** a standard mutex type is available and adequate.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-STA-005: Make every module that holds a lock or cache across `fork` reachable from `fork`, either as an exported `const` pointer `__<name>_lockptr` or an `__<name>_atfork(int who)` hook; `fork` takes them in a fixed order and the child writes each lock's initial value rather than unlocking.

- **Rationale:** after `fork` only the calling thread exists, so the child must not inherit a lock another
  thread held mid-update. Exporting a `const` pointer keeps the lock itself `static`; a weak null default lets
  `fork` skip modules that are not linked. The hook's single signed argument (`<0` prepare, `0` parent, `>0`
  child) keeps the protocol uniform. The child writes initial values because waiter counts and reader
  references taken in the parent belong to threads that no longer exist.
- **Evidence:**
  - `src/internal/fork_impl.h:3-21`: the central list of `__*_lockptr` declarations and `_atfork(int)` hooks.
  - `src/exit/atexit.c:24-25`, `src/thread/sem_open.c:27-28`, `src/stdio/ofl.c:6-7`, `src/misc/syslog.c:16,22`,
    `src/malloc/lite_malloc.c:35-36`, `src/prng/random.c:26-27`, `src/time/__tz.c:38-39`,
    `src/locale/dcngettext.c:43-44`: `static volatile int lock[1]; volatile int *const __x_lockptr = lock;`.
  - `src/process/fork.c:8-21,36-41`: weak null and no-op defaults for every pointer and hook.
  - `src/process/fork.c:50-62`: prepare in fixed order (ldso, keys, aio, ptc, lock table, malloc, thread list);
    `:75-84` release in reverse; `:77-80` parent `UNLOCK`s, child writes `**atfork_locks[i] = 0`; `:67-73` child
    marks other threads' `tid = -1` and zeroes the vm lock.
  - `src/process/_Fork.c:13-24`: child resets tid, robust list, thread list and `need_locks`.
  - `src/aio/aio.c:405-432`: three-way hook; child re-inits the rwlock, comment "there may have been more than one
    reference on it in the parent".
  - `src/thread/pthread_key_create.c:24-29`, `src/malloc/mallocng/glue.h:88-93`,
    `src/malloc/oldmalloc/malloc.c:540-556`: the same three-way hook, child resetting to the initial value.
- **Check:** every module-private lock or cache that a forked child would use appears in `fork_impl.h` and in
  `fork.c`'s table or hook calls; each child path writes the initial value. Violation: a new file-static lock
  missing from the fork list, or a child path that calls the normal unlock on a lock with shared counts.
  Exceptions: `ldso/dynlink.c:1497-1506` and `src/thread/pthread_atfork.c:30-37` unlock in the child, which is
  valid there because the forking thread itself holds those locks.
- **Applies when:** a multithreaded library must stay usable in a child after `fork` without `exec`.
- **Don't apply when:** the process never forks, or children always `exec` at once (use `posix_spawn`).
- **Strength:** core
- **Basis:** both (comments at `src/aio/aio.c:416-419,428-430`)
- **Transfer:** C-family

### MUSL-STA-006: Never hold a library-global lock while calling a user-supplied callback; release it around each call, retake it afterwards, and re-check state, refusing late registrations once the list is finished.

- **Rationale:** callbacks (exit handlers, constructors, TSD destructors, `dl_iterate_phdr` visitors) may call
  back into the same API. Holding the lock would deadlock; not re-checking after retaking it would let them
  corrupt the iteration.
- **Evidence:**
  - `src/exit/atexit.c:30-41`: unlock, `func(arg)`, relock per handler; `finished_atexit` with "Unlock to prevent
    deadlock if a global dtor attempts to call atexit"; `:52-57` refuses late registration.
  - `src/exit/at_quick_exit.c:16-22`: the same loop.
  - `ldso/dynlink.c:1583-1613`: `init_fini_lock` dropped while constructors run; `ctor_visitor` and
    `pthread_cond_wait` handle concurrent and recursive `dlopen`.
  - `ldso/dynlink.c:2217-2220`: `dlopen` releases its rwlock before running constructors.
  - `ldso/dynlink.c:2411-2416`: `dl_iterate_phdr` calls the visitor with no lock, taking the rwlock only to step
    to the next entry.
  - `src/thread/pthread_key_create.c:77-93`: `__pthread_tsd_run_dtors` does `__pthread_rwlock_unlock(&key_lock); dtor(val);
    __pthread_rwlock_rdlock(&key_lock);`.
- **Check:** find every call through a user-supplied function pointer; no library-global lock may be held at the
  call. Violation: such a call between `LOCK` and `UNLOCK`. Two deliberate exceptions: `__fork_handler`
  (`src/thread/pthread_atfork.c:25-36`) holds its own lock across the prepare/parent/child handlers to freeze the
  handler list over `fork`; and per-object FILE locks stay held around `fopencookie` hooks, since the FILE lock is
  recursive for its owner.
- **Applies when:** a library invokes user code while walking a structure guarded by its own lock.
- **Don't apply when:** the callback is documented as not allowed to re-enter, or the lock is recursive and
  per-object.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-STA-007: Compute one "secure mode" flag at startup from kernel-supplied credentials, and consult it before using any environment-supplied path or search list.

- **Rationale:** setuid and setgid programs must not honour `LD_LIBRARY_PATH`, `LD_PRELOAD`, a relative
  `$ORIGIN`, `MUSL_LOCPATH`, `NLSPATH` or an absolute `TZ` file, or an unprivileged user could make them read
  attacker files. One flag set once keeps every check consistent, and the public queries report the same flag.
- **Evidence:**
  - `src/env/__libc_start_main.c:42-56`: compare uid/euid, gid/egid and `AT_SECURE`; reopen closed fds 0-2 on
    `/dev/null`; set `libc.secure`.
  - `ldso/dynlink.c:1817-1824`: the same computation; `LD_LIBRARY_PATH`/`LD_PRELOAD` read only `if (!libc.secure)`.
  - `ldso/dynlink.c:917-925,953-955`: `$ORIGIN` refused for the main program and for relative origins in secure
    mode, with the reasoning in comments.
  - `src/env/secure_getenv.c:7`: `return libc.secure ? NULL : getenv(name);`.
  - `src/locale/locale_map.c:66`, `src/locale/catopen.c:37`: `MUSL_LOCPATH` and `NLSPATH` ignored when secure.
  - `src/time/__tz.c:168-175`: absolute or `.`-relative `TZ` files only when not secure, except
    `/etc/localtime`.
  - `src/misc/issetugid.c:7`, `src/misc/getauxval.c:8`: the public queries return the same `libc.secure`.
- **Check:** list every `getenv` of a variable that names a file or search path the library opens on its own
  behalf; each must test `libc.secure`. Violation: a new such `getenv` with no check. Exception in this tree:
  `src/time/getdate.c:13` reads `DATEMSK` and opens it without a secure-mode check. (`PATH` in `execvp`, `HOME`
  in `glob` and `PWD` in `get_current_dir_name` serve the caller's own request and are not gated.)
- **Applies when:** library code may run with raised privileges, or untrusted callers control the environment.
- **Don't apply when:** the program never runs privileged and the environment is trusted.
- **Strength:** core
- **Basis:** both (comments at `ldso/dynlink.c:1820,917-923`, `src/time/__tz.c:168-170`)
- **Transfer:** any language

### MUSL-STA-008: Skip internal locking entirely while the process is single-threaded: a global `need_locks` flag turns on at the first thread and is cleared lazily, objects that can never be shared carry `lock = -1`, and hot paths test the flag before any atomic.

- **Rationale:** most programs never create threads, so a libc lock should cost one load. The `-1` state lets
  the first lock taken after the last other thread exits turn locking off safely. Stack-private FILEs inside
  `snprintf` or `strtol` are invisible to other threads and never need a lock.
- **Evidence:**
  - `src/thread/__lock.c:21-25`: return at once if `!need_locks`; clear it when it was negative.
  - `src/thread/pthread_create.c:354`: `if (!libc.threads_minus_1++) libc.need_locks = 1;`; `:142-147` sets `-1`
    when the count drops to zero, with the ordering comment.
  - `src/process/_Fork.c:23`: the child sets `-1`; `src/process/fork.c:52`: fork-time locking only if needed.
  - `src/stdio/vsnprintf.c:43`, `src/stdio/vsscanf.c:22`, `src/stdio/vdprintf.c:8`, `src/stdlib/wcstol.c:40`,
    `src/stdlib/wcstod.c:38`: stack FILEs with `lock = -1`.
  - `src/stdio/__fdopen.c:55`, `src/stdio/fmemopen.c:124`, `src/stdio/open_memstream.c:96`:
    `if (!libc.threaded) f->lock = -1`; `src/thread/pthread_create.c:250-256` turns every open FILE's lock on at
    the first `pthread_create`.
  - `src/internal/stdio_impl.h:10` (`FLOCK` skips when `lock < 0`), `src/stdio/getc.h:18-20`: the lock-free test.
  - `src/malloc/mallocng/glue.h:57,68-75`: `MT` is `libc.need_locks`; `src/malloc/mallocng/free.c:129-141`
    frees a middle slot with a plain store when single-threaded and a CAS otherwise;
    `src/malloc/oldmalloc/malloc.c:30-36` the same flag test.
- **Check:** each internal lock path begins with a cheap "is locking needed" test that stays correct across
  thread creation and exit; each FILE construction sets `lock` deliberately. Violation: an atomic
  read-modify-write on every call in single-threaded programs, or a flag that can clear while another thread
  exists. Observed gap: `src/stdio/fopencookie.c` never sets `lock = -1`, so cookie streams always lock.
- **Applies when:** a library's internal locks are hot and most users are single-threaded.
- **Don't apply when:** the library is always used multithreaded, or objects can escape to other threads with no
  hook that re-enables locking.
- **Strength:** core
- **Basis:** both (comment at `src/thread/pthread_create.c:142-146`)
- **Transfer:** C-family

### MUSL-STA-009: Disable thread cancellation around any span that holds a resource across a cancellation point or must finish or roll back, saving the caller's state and restoring exactly that state on every exit.

- **Rationale:** a cancellation point in the middle (`open`, `read`, `connect`, `poll`, a futex wait) would leak an
  fd, a FILE, a mapping or a table slot, or leave a half-built object. Restoring the saved state instead of
  forcing it back on respects callers that had already disabled cancellation. Where a blocking wait must stay
  cancellable, a cleanup handler releases the resources instead.
- **Evidence:**
  - Thread and process: `src/thread/sem_open.c:75,157,161`; `src/thread/__timedwait.c:67-69`;
    `src/thread/synccall.c:61,119`; `src/process/posix_spawn.c:179,216`.
  - Syscall wrappers: `src/mman/shm_open.c:32-34`; `src/misc/openpty.c:18,34,38` (restored on success and on
    `fail:`); `src/misc/getentropy.c:17,30`; `src/mq/mq_notify.c:78,85,90`; `src/misc/forkpty.c:19,35,53`.
  - Passwd: `src/passwd/getpwent_a.c:17,50`; `src/passwd/getpw_a.c:28,139`; `src/passwd/getgr_r.c:16,36`;
    `src/passwd/fgetspent.c:11-13`; cleanup-handler alternative at `src/passwd/getspnam_r.c:107,122`.
  - Network: `src/network/lookup_name.c:367,434` (the RFC 6724 sort that opens probe sockets);
    `src/network/getaddrinfo.c:67-71`; `src/network/res_msend.c:102,168-169,311` (disabled during setup, then
    `pthread_cleanup_push` before re-enabling for the poll loop); `src/network/if_nameindex.c:92,110`.
  - Search: 30 files call `pthread_setcancelstate(PTHREAD_CANCEL_DISABLE, ...)`, in thread, process, misc,
    mman, mq, passwd, network and ldso.
- **Check:** in any function that is not itself a cancellation point, or that holds a resource while calling
  one, look for the save/disable/restore triple or a cleanup handler, and for the restore on every error path.
  Violation: a cancellable call between acquiring and releasing a resource with neither in place, or restoring a
  hard-coded state. Apparent bug in this tree: `src/time/getdate.c:18` passes `PTHREAD_CANCEL_DEFERRED` (value
  0, the same as `ENABLE`) where the pattern calls for `DISABLE`, so cancellation stays enabled while it holds
  the `DATEMSK` FILE.
- **Applies when:** code runs under deferred cancellation or any asynchronous abort (task cancellation, async
  exceptions).
- **Don't apply when:** there is no cancellation model, or language scoping already releases resources on
  unwind.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### MUSL-STA-010: Mark each cancellation point by issuing its blocking syscall through `syscall_cp`/`__syscall_cp` (or a `_cp`-suffixed primitive), use the plain form everywhere else including cleanup, and act on cancellation only before the syscall starts or after it fails with `EINTR` with no side effect.

- **Rationale:** whether a call is a cancellation point is part of its contract, and naming it at the call
  makes the choice visible. Cleanup with raw `__syscall(SYS_close, ...)` can never be cancelled halfway and leak.
  POSIX cancellation must not lose completed work: the asm region `__cp_begin` to `__cp_end` makes "flag checked,
  syscall not yet entered" one address range the signal handler can test, which a C flag check could not do
  without a race.
- **Evidence:**
  - Marked points: `src/unistd/read.c:6`, `src/unistd/fsync.c:6`, `src/mman/msync.c:6`, `src/select/poll.c:9`,
    `src/termios/tcdrain.c:7`; `src/fcntl/fcntl.c:15` (only `F_SETLKW` is a cancellation point).
  - `src/process/waitpid.c:6` (`sys_wait4_cp`), `src/process/waitid.c:6`, `src/signal/sigsuspend.c:6`,
    `src/signal/sigtimedwait.c:15,19`, `src/time/clock_nanosleep.c:16,33`; `src/network/connect.c:6`,
    `src/network/recvfrom.c:6` (`socketcall_cp`).
  - Twins: `src/thread/__timedwait.c:32` (`__timedwait_cp`) and `:63-70` (`__timedwait` = the `_cp` form with
    cancellation disabled); `src/thread/sem_timedwait.c:25` (a cancellation point) uses `_cp`,
    `src/thread/pthread_mutex_timedlock.c:85` (not one) uses the plain form.
  - Raw close on cleanup paths: `src/dirent/opendir.c:16`, `src/stat/fchmodat.c:38`,
    `src/unistd/faccessat.c:51,55`, `src/mq/mq_notify.c:71,83`.
  - Mechanism: `src/thread/x86_64/syscall_cp.s:14-29` (`__cp_begin` tests `*cancel`, then the syscall, then
    `__cp_end`); `src/thread/pthread_cancel.c:64-70` redirects the PC to `__cp_cancel` only inside that range,
    otherwise re-raises (`:72`); `:29-35` never cancels `close` after `EINTR`; `:11-14` masked mode returns
    `-ECANCELED`; `src/thread/pthread_cond_timedwait.c:97-98,162-171` uses masked mode and suppresses
    cancellation once a signal was consumed.
  - Search: `_cp` call sites appear in thread, unistd, network, select, linux, fcntl, mq, ipc, process, signal,
    mman, termios, time and aio.
- **Check:** compare each blocking wrapper with the standard's list of required cancellation points; each uses a
  `_cp` primitive, and every non-point and every cleanup path uses the plain one. Violation: a `_cp` call inside
  a non-cancellation-point function without cancellation disabled, a cancellable call in cleanup, or a cancel
  flag checked after a syscall that succeeded. Note: stdio reads and writes use plain `syscall`
  (`src/stdio/__stdio_read.c:12`, `src/stdio/__stdio_write.c:20`), so musl's stdio functions are not
  cancellation points.
- **Applies when:** implementing cancellable or interruptible blocking operations.
- **Don't apply when:** there is no cancellation concept, or aborts happen only at cooperative safe points.
- **Strength:** core
- **Basis:** both (comments in `src/thread/pthread_cancel.c` and `syscall_cp.s` symbols)
- **Transfer:** C-family

### MUSL-STA-011: Block application signals before taking any internal lock that an async-signal-safe function may also take, restore the saved mask after release, and block all signals, internal ones included, where even cancellation or synccall must not interrupt.

- **Rationale:** a signal handler calling an AS-safe function that needs the same lock would deadlock, and
  blocking first makes the lock AS-safe. There are two tiers because blocking all signals before a lock that
  `__synccall` contends would deadlock it, while some regions (thread teardown, `_Fork`, `pthread_kill` used by
  `pthread_cancel`) must not take even internal signals.
- **Evidence:**
  - `src/thread/pthread_create.c:341-344`: "Application signals (but not the synccall signal) must be blocked
    before the thread list lock can be taken, to ensure that the lock is AS-safe."
  - `src/thread/synccall.c:52-60`: the two-step order with its justification.
  - `src/thread/pthread_kill.c:8-11`: blocks all signals because `pthread_cancel` must be async-cancel-safe.
  - `src/thread/pthread_create.c:152-156`: a detached thread exiting blocks even internal signals ("will not
    have a stack").
  - `src/signal/raise.c:9-11`, `src/signal/sigqueue.c:17-20`, `src/signal/sigaction.c:75-78`.
  - `src/process/fork.c:51`, `src/process/_Fork.c:33-34`, `src/exit/abort.c:18-19`.
  - `src/aio/aio.c:44-47`: "Taking any aio locks requires having all signals blocked ... close is required to
    be async-signal safe".
- **Check:** every internal lock reachable from an AS-safe function is taken only inside a block/restore bracket.
  Violation: such a lock taken with signals unblocked.
- **Applies when:** library state is shared with async-signal-safe entry points.
- **Don't apply when:** no AS-safe function touches the state.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### MUSL-STA-012: Hide implementation-internal signals (32-34) at every application-facing boundary: reject them in `sigaction`/`sigaddset`/`sigdelset`, leave them out of `sigfillset`, strip them from returned masks, and unblock them before any application handler can see a ucontext.

- **Rationale:** the library uses these signals for timers, cancellation and synccall. If an application could
  block, catch or even observe them, those mechanisms would fail silently.
- **Evidence:**
  - `src/internal/pthread_impl.h:129-131`: `SIGTIMER 32`, `SIGCANCEL 33`, `SIGSYNCCALL 34`.
  - `src/signal/sigaction.c:67-70`: `sig-32U < 3` gives `EINVAL`.
  - `src/signal/sigaddset.c:7`, `src/signal/sigdelset.c:7`: the same check.
  - `src/signal/sigfillset.c:7-8,14`: masks `0x7fffffff`/`0xfffffffc` omit bits 32-34.
  - `src/thread/pthread_sigmask.c:10-16`: clears those bits from `*old`.
  - `src/signal/sigaction.c:28-40`: unblocks `SIGPT_SET` before the first handler is installed, with the reason.
  - `src/process/posix_spawn.c:55-56`: in the child, internal signals that had handlers become `SIG_IGN`, not
    `SIG_DFL`.
- **Check:** list every public function that accepts or returns a signal number or set; each filters the
  reserved signals. Violation: a path where the application can block, handle or read one.
- **Applies when:** a runtime reserves any shared, application-visible resource (signals, fds, ids) for itself.
- **Don't apply when:** nothing is reserved.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-STA-013: Make release safe against self-synchronised destruction: after the atomic that releases the last user, touch nothing of the object except a wake on its address, and make destroy and unmap paths wait on the vm lock for in-flight unlockers.

- **Rationale:** POSIX allows destroying or unmapping a mutex, barrier or condition variable as soon as another
  thread can see it released. Unlock code that reads fields after the releasing store risks use-after-free.
  `__vm_lock`/`__vm_wait` make destroy and `munmap` paths wait for unlockers still inside the object.
- **Evidence:**
  - `src/thread/pthread_cond_timedwait.c:31-46`: "Self-synchronized-destruction-safe lock functions"; `unlock`
    does `a_swap` and then only wakes the address.
  - `src/thread/pthread_barrier_wait.c:37-47`: "recursive unlock suitable for self-sync'd destruction", waiter
    count read before the CAS, inside `__vm_lock`.
  - `src/thread/pthread_mutex_unlock.c:23-26,43-46`: `__vm_lock` around the robust-list unlink and release.
  - `src/thread/pthread_mutex_destroy.c:5-8`, `src/thread/pthread_barrier_destroy.c:12`: destroy calls
    `__vm_wait`.
  - `src/thread/pthread_create.c:79-83`: `__vm_wait` before `__unmapself`.
- **Check:** in each unlock or release, find the releasing atomic; no dereference of the object may follow except
  a wake on its address. Violation: reading a waiter count or type field after the releasing store.
- **Applies when:** objects may be freed by a thread that has just acquired or observed them.
- **Don't apply when:** lifetime is managed by reference counting or garbage collection outside the primitive.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family

### MUSL-STA-014: In a `CLONE_VM|CLONE_VFORK` spawn child, reset every handled signal before unblocking, use raw syscalls instead of library wrappers that touch shared state, and report failure to the parent through a close-on-exec pipe.

- **Rationale:** the child shares the parent's memory. A parent signal handler running in the child, or a
  library call that synchronises with other threads (such as `setuid`'s synccall), would corrupt the parent.
  The CLOEXEC pipe turns "exec succeeded" into EOF and failure into an error number.
- **Evidence:**
  - `src/process/posix_spawn.c:44-66`: the comment and the disposition reset, using `__get_handler_set`, which
    `sigaction` maintains (`src/signal/sigaction.c:13-16,24-26`).
  - `src/process/posix_spawn.c:77-83`: "Use syscalls directly because the library functions attempt to do a
    multi-threaded synchronized id-change, which would trash the parent's state".
  - `src/process/posix_spawn.c:157-165,204-205`: the error is written to and read from the pipe.
  - `src/process/posix_spawn.c:186,190,192,198-201`: all signals blocked and `__abort_lock` held across the
    clone; the pipe is `O_CLOEXEC`.
- **Check:** code running in a memory-sharing child calls only raw syscalls and has no handler able to run before
  exec. Violation: a libc wrapper with locks, `malloc`, or unblocking signals before resetting handlers.
- **Applies when:** implementing vfork-style process creation.
- **Don't apply when:** the child has its own copy of memory and may use the library freely.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-specific

### MUSL-STA-015: Lock a stream with the scoped macro pair `FLOCK(f)`/`FUNLOCK(f)` in the same block on every path, and put shared work in an `_unlocked` worker that the public function wraps.

- **Rationale:** the FILE lock is recursive for its owner (owner tid in the lock word), so `FLOCK` records whether
  this call actually took it and only that call releases it. Internal callers that already hold the lock reuse
  the worker without locking again, and locking sits in one visible place per entry point.
- **Evidence:**
  - `src/internal/stdio_impl.h:10-11`: `FLOCK` declares `__need_unlock`, `FUNLOCK` tests it.
  - `src/stdio/__lockfile.c:6-8`: the owner check returns 0, meaning "did not lock".
  - `src/stdio/fgets.c:13,17,44`: an early exit calls `FUNLOCK` first; `src/stdio/getdelim.c:15,20,50,66,78`.
  - `src/stdio/fseek.c:4-41`: `__fseeko_unlocked` worker and `__fseeko` wrapper; `src/stdio/ftell.c:5-27`;
    `src/stdio/fputwc.c:7-37`; `src/stdio/rewind.c:5-8` reuses the unlocked worker under its own lock.
  - Search: 32 files use `FLOCK(`, all also use `FUNLOCK`; 29 are in `src/stdio`, the others
    (`src/misc/getopt.c:20,25`, `src/signal/psignal.c:11,26`) hold `stderr`'s lock across several stdio calls.
- **Check:** every return between `FLOCK` and the end of the function is preceded by `FUNLOCK`; logic shared by
  two locked entry points lives in an `_unlocked` worker. Violation: an early `return` that skips `FUNLOCK`, or two
  locked functions with duplicated bodies.
- **Applies when:** C code with recursive per-object locks and several exits.
- **Don't apply when:** the language has scoped guards (RAII, `with`, `defer`).
- **Strength:** local (all uses guard FILE objects; the misc and signal files are stdio clients)
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-STA-016: Apply process-wide attributes that Linux keeps per thread (uids, gids, supplementary groups, rlimits) to every thread through `__synccall`, gathering the result in a stack context struct.

- **Rationale:** POSIX defines these as process attributes but the Linux syscalls change only the calling thread.
  Broadcasting makes the library, not the kernel, deliver POSIX semantics; if one thread fails after another has
  succeeded, the process is killed rather than left with mixed credentials.
- **Evidence:**
  - `src/unistd/setxid.c:11-34`: `do_setxid` per thread, SIGKILL on partial failure (comment at `:17-20`), ctx
    struct on the stack.
  - `src/linux/setgroups.c:29-36`: the same shape.
  - `src/misc/setrlimit.c:33-46`: used only when `prlimit64` is unavailable.
- **Check:** for each wrapper that changes credentials or limits, check whether it reaches all threads.
  Violation: a direct syscall that leaves other threads with old credentials.
- **Applies when:** the substrate has narrower scope than the semantics you promise.
- **Don't apply when:** the substrate already applies the change process-wide.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-STA-017: Keep the maths library free of mutable global state: all tables `const`, and the one standard-required global (`signgam`) written only by non-reentrant wrappers around reentrant `_r` cores.

- **Rationale:** the maths functions are thread-safe and async-signal-safe by construction; the one global the
  standard mandates is isolated behind a wrapper.
- **Evidence:**
  - `src/math/signgam.c:4-6`: `int __signgam = 0;` and the weak alias `signgam`.
  - `src/math/lgamma.c:6`: `return __lgamma_r(x, &__signgam);`.
  - `src/math/lgamma_r.c:13-15`: "Reentrant version ... with user provide pointer for the sign".
  - `src/math/exp_data.h:15`: tables are `extern hidden const`.
  - Search: no non-`const` file-scope or function-static variable in `src/math`, `src/complex` or `src/fenv`
    except `__signgam`; only the `lgamma*` files reference it.
- **Check:** grep numeric code for non-`const` file-scope or `static` variables. Violation: a mutable cache or
  table outside the standard's requirements.
- **Applies when:** library code may run in threads or signal handlers.
- **Don't apply when:** a cache is a deliberate, synchronised design choice.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

## LIM: Limits and input validation

### MUSL-LIM-001: Range-check an integer with one unsigned comparison of its offset from the low bound (`(unsigned)x - lo < n`, `x > 2U`), so negative and too-large values fail the same test.

- **Rationale:** one branch covers both ends, because negative values wrap to huge unsigned ones. It matters for
  `char` input that may be signed, for `EOF`, and for table indexes.
- **Evidence:**
  - `src/thread/pthread_attr_setdetachstate.c:5` (`state > 1U`); `src/thread/pthread_barrier_init.c:5`
    (`count-1 > INT_MAX-1` also rejects 0); `src/thread/pthread_attr_setstack.c:5`;
    `src/thread/pthread_sigmask.c:8`.
  - `src/signal/sigaction.c:67` (`sig-1U >= _NSIG-1`); `src/process/posix_spawn.c:55` (`i-32<3U`).
  - `src/ctype/isdigit.c:6`; `src/multibyte/internal.h:21`; `src/stdio/vfprintf.c:100` (`OOB`);
    `src/stdio/fmemopen.c:25`; `src/string/strsignal.c:121`.
  - `src/time/__tz.c:44`; `src/time/strftime.c:55` (`tm_wday > 6U`); `src/search/tsearch.c:54`;
    `src/time/__year_to_secs.c:3`.
  - `src/network/dns_parse.c:16` (`*p-1U < 127`); `src/network/res_mkquery.c:18`; `src/regex/regcomp.c:864`;
    `src/regex/fnmatch.c:234`; `src/crypt/crypt_blowfish.c:621-625`.
  - `src/internal/intscan.c:65`, `src/internal/floatscan.c:53`: `c-'0'<10U` digit loops.
  - Search: unsigned-offset comparisons of this form appear in thread, internal, time, stdio, locale, passwd,
    regex, stdlib, multibyte, string, process and conf.
- **Check:** bounded-integer and character-class tests use a single unsigned comparison. Violation: a signed
  `if (x > 1)` that lets negatives through to a table index, or `c >= 'a' && c <= 'z'` on a possibly signed
  `char`.
- **Applies when:** validating small integer ranges or byte classes in C.
- **Don't apply when:** operands are floating point, or readers unfamiliar with the idiom matter more; then
  comment it or spell out both bounds.
- **Strength:** core
- **Basis:** practised
- **Transfer:** C-family

### MUSL-LIM-002: Rule out overflow before the arithmetic: compare in divide-the-limit or subtract-from-the-limit form, cap object sizes and offsets at `PTRDIFF_MAX`/`SSIZE_MAX`-derived limits, check bounded counters before incrementing, and fail with the specified error (or saturate into a value the next step rejects).

- **Rationale:** the check itself cannot overflow (`a >= size || b >= size - a` instead of `a + b > size`). An
  object larger than `PTRDIFF_MAX` makes pointer subtraction undefined. Counters that share a word with lock
  flags must never wrap. Saturating a request to `SIZE_MAX` folds overflow into the existing out-of-memory path.
- **Evidence:**
  - Allocation: `src/malloc/calloc.c:35-38` (`n && m > (size_t)-1/n`); `src/malloc/reallocarray.c:7-10`;
    `src/malloc/oldmalloc/malloc.c:236-245` ("Result of pointer difference must fit in ptrdiff_t");
    `src/malloc/mallocng/meta.h:240-247`; `src/mman/mmap.c:21-24` (`len >= PTRDIFF_MAX`).
  - `ldso/dynlink.c:1210` (`n_th > SSIZE_MAX / per_th` sets `alloc_size = SIZE_MAX`), `:878`, `:915`;
    `src/internal/intscan.c:65-67`, `src/internal/floatscan.c:53` (accumulation stops before overflow);
    `src/conf/sysconf.c:186,220` (results clamped to `LONG_MAX`).
  - Stdio: `src/stdio/vfprintf.c:447-450` (comment, `l > INT_MAX - cnt`); `src/stdio/ftell.c:32-35`
    (`EOVERFLOW`); `src/stdio/fmemopen.c:92-95`; `src/stdio/open_memstream.c:33`
    (`off > SSIZE_MAX-base`); `src/stdio/open_wmemstream.c:35` (`SSIZE_MAX/4`); `src/stdio/getdelim.c:37`.
  - Counters: `src/thread/pthread_mutex_trylock.c:19` (`EAGAIN`); `src/thread/pthread_rwlock_tryrdlock.c:10`;
    `src/thread/sem_post.c:11-13` (`EOVERFLOW`); `src/thread/sem_open.c:63-68` ("Avoid possibility of overflow
    later").
  - Untrusted offsets: `src/locale/__mo_lookup.c:16,23,29` (`o>=size-4*n`, each string bounded and NUL-checked);
    `src/passwd/getgr_a.c:78,93-94` (`name_len > SIZE_MAX - len`); `src/time/clock.c:11-12`.
- **Check:** every `a*b` or `a+b` on a size, offset or count from a caller, file or kernel is preceded by a
  divide- or subtract-form check, or saturates into a value the next step rejects; every caller-sized
  allocation or seek target is bounded below `PTRDIFF_MAX`; every increment of a bounded shared counter is
  preceded by a limit test. Violation: multiply then check, `cnt += l` with no guard, or `malloc(m*n)`.
- **Applies when:** sizes or numbers come from files, the kernel, callers, or are returned in narrower types than
  those that feed them.
- **Don't apply when:** operands are small compile-time constants, or the language has checked arithmetic.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-003: Size fixed buffers from type widths or a named limit plus a stated constant, check input against that same limit before copying, and say where the size comes from when the expression does not show it.

- **Rationale:** the bound is provable at compile time and holds on every target, so the core routines need no
  allocation and cannot fail for lack of memory, and an attacker who controls input size cannot exhaust memory.
  A size tied to a named limit tells the next maintainer whether it must change when something else changes.
- **Evidence:**
  - Type widths: `src/stdio/vfprintf.c:440` (`buf[sizeof(uintmax_t)*3]`), `:196` (`ebuf0[3*sizeof(int)]`);
    `src/stdio/fputwc.c:9` (`mbc[MB_LEN_MAX]`); `src/stdlib/qsort.c:95,160` (`14*sizeof(size_t)+1`,
    `12*sizeof(size_t)`).
  - Literal plus width: `src/thread/pthread_getname_np.c:11`, `src/thread/pthread_setname_np.c:12`
    (`sizeof "/proc/self/task//comm" + 3*sizeof(int)`); `src/process/fexecve.c:11` (`15 + 3*sizeof(int)`).
  - Named limit, same limit checked: `src/process/execvp.c:22-30` (`strnlen` against `NAME_MAX`/`PATH_MAX`
    bounds the VLA); `src/thread/pthread_setname_np.c:15`; `src/passwd/getspnam_r.c:8-13` (stated: no allocation,
    to prevent memory exhaustion), `:63` (`path[20+NAME_MAX]`), `:83-84`; `src/time/__tz.c:25-26,96-104`
    (`TZNAME_MAX`); `src/locale/dcngettext.c:53-55`.
  - Comment gives the origin: `src/search/tsearch.h:4-5` (AVL height bound for `MAXH`);
    `src/network/lookup.h:40-43` (`MAXADDRS 48` derived from two 512-byte DNS packets);
    `src/network/sendmsg.c:11-14` (255 fds from old kernels' `SCM_MAX_FD`); `src/network/sendmmsg.c:14` ("matches
    the kernel"); `src/crypt/crypt.c:6-8` ("needs to be updated if longer hashes are added").
- **Check:** every fixed array that receives external or unbounded data has a size expressed from a type width or
  a named limit, a length test against that same constant before the copy, and a comment when the derivation is
  not in the expression. Violation: `char buf[64]` with no derivation, a copy checked against a different
  constant, or a VLA sized by an unbounded `strlen`.
- **Applies when:** the worst case can be derived from type widths or a protocol or system limit.
- **Don't apply when:** the data legitimately exceeds any fixed limit; allocate or stream instead.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-004: Treat data from outside the process (kernel aux vectors, ELF dynamic sections, other processes, network packets, message catalogues) as hostile: check every length, offset and index against the end or the table size before reading, ignore unknown keys, and reject replies that do not match the request.

- **Rationale:** newer kernels add aux keys; a malicious nscd "should be ignored rather than causing a crash";
  DNS replies can be truncated, forged or built with compression loops. One unchecked length is a memory-safety
  bug.
- **Evidence:**
  - `src/env/__libc_start_main.c:25,29`: `aux[AUX_CNT]` filled only `if (auxv[i]<AUX_CNT)`;
    `ldso/dlstart.c:32-34,66-68`: the same for `aux` and `dyn`; `ldso/dynlink.c:218-227` (`decode_vec`).
  - `src/conf/sysconf.c:176-178`, `src/conf/fpathconf.c:30-33`: index checked against
    `sizeof(values)/sizeof(values[0])`, `EINVAL` otherwise; `src/errno/strerror.c:37`: out-of-range codes map to
    entry 0.
  - `src/passwd/nscd_query.c:102-109` (version check, `EIO`); `src/passwd/getpw_a.c:70-86` (zero and oversized
    lengths rejected), `:115-129` (NUL termination and key match, with the comment); `src/passwd/getgr_a.c:76-95`.
  - `src/locale/__mo_lookup.c:16,23,29`: every catalogue offset and string checked against the file size.
  - `src/network/dns_parse.c:10,16-27`: header length checked, every skip and record length tested against
    `r+rlen`; `src/network/dn_expand.c:8-22`: pointer targets and label lengths tested against `end` and the
    output space.
  - `src/network/res_msend.c:212-224`: short packets, unknown senders and unknown query ids ignored; `:295`:
    TCP replies under 13 bytes rejected; `src/network/lookup_name.c:129,133,182`: A/AAAA records must be 4/16
    bytes, reported length clamped to the buffer.
- **Check:** in each consumer of external data, every read through a pointer or index derived from that data is
  preceded by a bound test against the buffer end or table size; every tag/value decoder skips keys it does not
  know. Violation: trusting a count or length field without comparing it with the remaining bytes, or indexing
  a table by an outside number unchecked.
- **Applies when:** consuming tag/value data, enum arguments, IPC replies or binary protocols from outside the
  module.
- **Don't apply when:** the index is produced internally from a closed set.
- **Strength:** core
- **Basis:** both (comments at `src/passwd/getpw_a.c:70-72,115-117`)
- **Transfer:** any language

### MUSL-LIM-005: Walk nesting driven by input with a loop and a capped explicit stack or iteration counter, or give recursive descent an explicit depth budget, and treat exhausting it as an error.

- **Rationale:** recursion depth set by the input (parenthesis nesting, compression pointers, plural-form
  expressions) could exhaust the caller's thread stack; an explicit cap fails with an error code instead.
- **Evidence:**
  - `src/regex/regcomp.c:957-1082`: `tre_parse` handles nesting by pushing on `ctx->stack`, not recursing;
    `:2710` caps the stack at 1,024,000 items; `:346-348` `tre_stack_push` returns `REG_ESPACE` at the cap.
  - `src/regex/regcomp.c:2147-2150`: `tre_match_empty` walks the tree with the explicit stack.
  - `src/network/dn_expand.c:10-11`: compression pointers followed in a loop bounded by an iteration counter
    ("detect reference loop using an iteration counter").
  - `src/regex/glob.c:141,160`: `do_glob` recurses per path component, but each level adds at least one byte to a
    `PATH_MAX` buffer, so depth is bounded.
  - `src/locale/pleval.c:20` ("recursive descent expression evaluator with stack depth limit"), `:43,137,156`
    (budget 100, decremented per level); `:82-83` division by zero is also an error.
  - Known gaps are flagged: `src/regex/regcomp.c:1090-1093` (TODO to recurse with a stack), `:2632` ("XXX -
    recurse using a stack!").
- **Check:** find recursive functions whose depth depends on input; each has an explicit bound, has been made
  iterative, or is marked as a known gap. Violation: unbounded recursion on nesting depth from untrusted input.
- **Applies when:** parsers and tree walks over untrusted or user-supplied structures.
- **Don't apply when:** depth is bounded by a small constant by construction.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-006: Give every collection filled from outside data a named maximum and stop at it, and cap the length of untrusted input at the format's maximum with a bounded scan before doing other work.

- **Rationale:** fixed caps keep buffers and run time bounded however large a hosts file, DNS reply or pattern
  is, and a bounded scan means an attacker cannot make the code measure or copy an arbitrarily long string;
  later stack buffers can then be sized exactly.
- **Evidence:**
  - `src/network/lookup.h:32,40-44`: `MAXNS 3`, `MAXADDRS 48` (with its derivation), `MAXSERVS 2`;
    `src/network/lookup_name.c:64,125` stop at `MAXADDRS`; `src/network/resolvconf.c:63` and
    `src/network/lookup_serv.c:83` ignore extra entries once full.
  - `src/regex/regcomp.c:457-459` (bracket literals capped at `1<<15`), `:502,587-588` (`MAX_NEG_CLASSES`
    64), `:2710` (compile stack); `src/regex/regexec.c:215-226` (three `SIZE_MAX/(8*...)` checks before sizing);
    `src/network/if_nameindex.c:64`.
  - Bounded scans: `src/network/lookup_name.c:315-317` (`strnlen(name, 255)`, empty or too long rejected);
    `src/network/dn_comp.c:63-65`, `src/network/res_mkquery.c:12-18`, `src/network/res_querydomain.c:7-9`.
  - `src/crypt/crypt_md5.c:206-208`, `src/crypt/crypt_sha256.c:197-199`, `src/crypt/crypt_sha512.c:218-220`:
    keys longer than `KEY_MAX` rejected before hashing; `src/regex/regcomp.c:719`: repetition digits stop above
    `RE_DUP_MAX`.
  - Outside network code: `src/locale/dcngettext.c:53-55` (`strnlen` against `NAME_MAX+1` and `PATH_MAX`,
    `EINVAL`); `src/process/execvp.c:22-26` (`strnlen(file, NAME_MAX+1)`, `ENAMETOOLONG`).
- **Check:** for each array or list grown from external data, find the named cap and what happens at it; at each
  entry point taking a string from outside, the first length operation is bounded by a named maximum.
  Violation: an unbounded `realloc` loop on attacker data, or `strlen` on untrusted input followed by a fixed
  buffer.
- **Applies when:** any buffer, collection or string whose contents come from outside the process and whose
  format has a maximum.
- **Don't apply when:** the protocol requires every item to be kept (then cap memory and fail loudly), or the
  format is genuinely unbounded (stream it).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-007: Handle overlong lines and tokens deliberately: truncate the stored copy but consume input to the token's true end, or discard the whole item; never act on the first N bytes as if they were the whole line.

- **Rationale:** parsing stays in step with the input, so an overlong field cannot be misread as the start of the
  next record or as a different, valid directive.
- **Evidence:**
  - `src/time/__tz.c:94-104`: store at most `TZNAME_MAX`, advance past the whole name.
  - `src/passwd/getspnam_r.c:108-116`: a `skip` flag discards the rest of an overlong line; a matching line that
    is overlong gives `ERANGE`.
  - `src/locale/catopen.c:63-70`: an overlong `NLSPATH` entry is dropped and parsing resumes at the next `:`.
  - `src/network/resolvconf.c:33-40`: "Ignore lines that get truncated rather than potentially misinterpreting
    them", consuming the rest of the line; `:46,52,58` clamp `ndots` to 15, `attempts` to 10, `timeout` to 60.
  - `src/network/getnameinfo.c:78,104`, `src/network/getifaddrs.c:137,186`, `src/network/if_nameindex.c:48`,
    `src/network/lookup_name.c:222`: names that do not fit are skipped, not truncated.
- **Check:** wherever a fixed buffer reads a line or token, see what happens on overflow: compliant code either
  stores a prefix and advances past the whole token, or skips the item. Numeric options have an upper clamp.
  Violation: a parser that stops at the buffer size and resumes mid-token.
- **Applies when:** line- or token-oriented text input into fixed buffers.
- **Don't apply when:** the buffer can grow and the full value is meaningful.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-008: Reject or filter names and values that could change the shape of a path or corrupt a later format (leading dot, slash, overlong, format delimiters) before using them.

- **Rationale:** user, locale and zone names come from the environment or from users and must not reach other
  directories; a salt containing `:` or a newline would break `/etc/shadow` lines; a host name from DNS or
  `/etc/hosts` is passed on to applications that may log it or put it in commands.
- **Evidence:**
  - `src/passwd/getspnam_r.c:74-76` ("Disallow potentially-malicious user names"), `:83-84` (reject a truncated
    path).
  - `src/locale/locale_map.c:50-52`: "Limit name length and forbid leading dot or any slashes".
  - `src/time/__tz.c:178`: zone names searched on the standard path must contain no `.`.
  - `src/crypt/crypt_sha512.c:262-265`, `src/crypt/crypt_sha256.c:240-243`: "reject characters that interfere
    with /etc/shadow parsing"; `src/crypt/crypt_des.c:666-672,944-945` (`ascii_is_unsafe`).
  - `src/network/lookup_name.c:18-24`: `is_valid_hostname` (length, valid multibyte, only alphanumerics, `.`, `-`
    or high bytes); `:92,121`: canonical names from hosts and CNAME records used only if they pass.
- **Check:** trace each untrusted value to the path or format it lands in; the code rejects that format's
  delimiters and path-changing characters first. Violation: `snprintf(path, ..., "%s/...", name)` with no prior
  character check, or a DNS name or salt copied into output unchecked.
- **Applies when:** values pass from one trust domain into a filesystem path or structured text format.
- **Don't apply when:** the name is a constant, or the output layer escapes values itself.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-009: Bound the total work of password hashing by capping key length and iteration count before the loop, and state the cost formula beside the limits.

- **Rationale:** hashes are computed on attacker-supplied keys and settings; without caps a single request could
  burn CPU for minutes.
- **Evidence:**
  - `src/crypt/crypt_sha512.c:189-196`: "key limit is not part of the original design, added for DoS
    protection. rounds limit has been lowered ... runtime is O(klen^2 + klen*rounds)".
  - `src/crypt/crypt_sha512.c:252-257`: rounds below `ROUNDS_MIN` raised, above `ROUNDS_MAX` rejected.
  - `src/crypt/crypt_sha256.c:168-175,230-235`: the same limits and handling.
  - `src/crypt/crypt_md5.c:181-182`: `KEY_MAX 30000` "added for DoS protection".
  - `src/crypt/crypt_blowfish.c:624-625,630-631`: cost digits restricted so the exponent is at most 19; below
    the minimum (16, passed at `:766`) is rejected.
- **Check:** each work-factor parameter read from input has a maximum enforced before the loop, and a comment
  says how cost scales. Violation: an iteration count from the setting used without an upper bound.
- **Applies when:** any deliberately slow function (KDF, password hash) exposed to untrusted callers.
- **Don't apply when:** never skip it; at least document the bound the caller must enforce.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-010: Match patterns with algorithms whose time is linear in the subject, and use a backtracking engine only for features that need one.

- **Rationale:** patterns and subjects are often attacker-influenced; a backtracking matcher used for everything
  gives exponential blow-ups.
- **Evidence:**
  - `src/regex/regexec.c:142-156`: the parallel TNFA matcher's worst case "is always linearly dependent on the
    length of the text".
  - `src/regex/regexec.c:1010-1020`: the backtracking matcher is chosen only when `tnfa->have_backrefs`.
  - `src/regex/regexec.c:469-490`: the backtracking matcher's cost is stated openly.
  - `src/regex/regcomp.c:864-868`: back-references are parsed only in BREs, so EREs always use the linear matcher.
  - `src/regex/fnmatch.c:1-14`: "Sea of Stars": head and tail matched once, each star-separated part matched at
    its first occurrence and never revisited.
  - Known gap, stated: `src/regex/regcomp.c:1016-1019`: `(a{255}){255}` "uses a lot of memory".
- **Check:** identify the matching algorithm for each pattern feature; a feature that needs no backtracking must
  not go through a backtracking path. Violation: a recursive backtracking glob or regex matcher used for patterns
  without back-references.
- **Applies when:** matching patterns against untrusted or large input.
- **Don't apply when:** inputs are tiny and trusted and code size matters more.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-011: When the kernel's argument type is narrower than the POSIX type, adapt at the wrapper: clamp where a shorter or saturated value is still correct, and reject where the kernel would misread the value.

- **Rationale:** a `size_t` length larger than the kernel's `int`, or a 64-bit `time_t` passed to a 32-bit
  syscall, would be truncated into a negative or wrong value. A short read is a legal result; a misread semaphore
  count or clock setting is not.
- **Evidence:**
  - `src/linux/getdents.c:8`, `src/dirent/posix_getdents.c:9`: `len` clamped to `INT_MAX`.
  - `src/ipc/shmget.c:8`: sizes above `PTRDIFF_MAX` become `SIZE_MAX` so the kernel rejects them.
  - `src/ipc/semget.c:9-13`: comment on the kernel's wrong type, then `EINVAL` above `USHRT_MAX`.
  - `src/select/select.c:17-26`: negative values give `EINVAL`, overflowing seconds saturate.
  - `src/signal/sigtimedwait.c:5-6,20`: on the 32-bit fallback the timeout is clamped (`CLAMP`).
  - `src/time/clock_settime.c:5,18-19`: on the 32-bit fallback a time that does not fit gives `ENOTSUP`.
  - `src/network/sendmmsg.c:10-14`: the kernel's wrong field types are worked around and `vlen` clamped to
    `IOV_MAX` ("matches the kernel").
  - Search: the `IS32BIT` clamp-or-reject helper is defined per file in thread, time, select, mq, network,
    signal, linux, ipc and stat.
- **Check:** for each wrapper passing a caller value into a narrower kernel field, look for an explicit clamp or
  reject. Violation: a silent implicit conversion.
- **Applies when:** wrapping an interface whose parameter types differ from yours.
- **Don't apply when:** the types match exactly.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-LIM-012: Publish implementation limits as fixed constants chosen by the library and stated in its headers, never derived from the build host, grouped by origin (implementation choice, arbitrary, standard minimum).

- **Rationale:** a binary's view of `PATH_MAX`, `PTHREAD_KEYS_MAX` or `BUFSIZ` must not depend on which machine
  built it. Grouping by origin tells readers how far each value can be relied on.
- **Evidence:**
  - `include/limits.h:64-73`: `/* Implementation choices... */` then `PTHREAD_KEYS_MAX 128`,
    `PTHREAD_STACK_MIN 2048` and others.
  - `include/limits.h:75-85`: `/* Arbitrary numbers... */` then `BC_BASE_MAX`, `LINE_MAX 4096`, `RE_DUP_MAX 255`.
  - `include/limits.h:111-112`: the POSIX/SUS minimums "come directly from SUS and have nothing to do with the
    host system".
  - `include/stdio.h:50-54`: `BUFSIZ 1024`, `FILENAME_MAX 4096`, `FOPEN_MAX 1000`, all fixed.
  - `arch/x86_64/bits/limits.h:1`: `PAGESIZE 4096` varies per arch but is still a constant, never probed.
- **Check:** look for limits computed at configure time from the build host, or limit macros that mix
  implementation choices with standard minimums without saying which is which.
- **Applies when:** publishing limits or capacities that compiled code will bake in.
- **Don't apply when:** the value really varies at run time; expose it through a query function (`sysconf`).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## PRF: Performance idioms

### MUSL-PRF-001: Prefer smaller code and memory over speed or completeness on rare paths, keep the default build size-leaning with only named hot components optimised for speed, and state each trade-off in a comment.

- **Rationale:** a libc is linked into everything, including static binaries and small systems; size
  and non-shareable memory cost every program, while most of the code is cold. Dropped completeness
  is written down so a reader can tell a choice from a bug, and the hot set is chosen in one visible
  build place rather than by pragmas in source.
- **Evidence:**
  - `src/conf/confstr.c:14-16`: "snprintf is overkill but avoid wasting code size to implement this
    completely useless function".
  - `src/env/__init_tls.c:141-143`: no mmap error check, "don't bloat the init code checking for
    error codes".
  - `src/network/lookup_name.c:369-373`: RFC 6724 rules 3, 4, 7 "omitted for having excessive runtime
    and code size cost and dubious benefit".
  - `src/crypt/crypt_des.c:1-6`: tables made static "in the interest of minimizing non-shareable
    memory usage and stack size requirements".
  - `src/crypt/crypt_blowfish.c:1-3`: "size-optimized version".
  - `src/crypt/crypt_sha512.c:320-327`: a permutation-table loop in place of 21 unrolled calls
    (`#if 1` over the unrolled form).
  - `src/regex/regerror.c:9-10`: message table converted to one string to avoid run-time relocations.
  - `Makefile:46`: `CFLAGS_AUTO = -Os -pipe` when the tree is not configured.
  - `configure:449-461`: the configured default is `-O2` with alignment padding, prefetching and
    loop-header copying turned off.
  - `configure:463` and `Makefile:118-119`: only `internal,malloc,string` get `-O3`, through a glob.
  - `configure:507-516`: `-ffunction-sections -fdata-sections`, for link-time size and a toolchain bug.
- **Check:** where code is shortened, loop-rolled, or drops optional spec behaviour or a defensive
  check, a comment says what was given up and why. A violation is a silent omission, heavy unrolling
  in code that is not hot, scattered `#pragma GCC optimize`, or one optimisation level for the whole
  library.
- **Applies when:** library or embedded code where footprint is a stated goal and the hot set is small.
- **Don't apply when:** measured hot paths where speed is the requirement, or the omitted check guards
  reachable, security-relevant behaviour.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-PRF-002: Test the common case first and return early (ASCII input, short needle, uncontended lock, already-initialised state, normal floating input through one `predict_false` range test), and for hot locking primitives put the uncontended path in a `static inline` and the contended path in a `__noinline__` function.

- **Rationale:** most inputs hit a narrow case, so the expensive path runs only for the minority. A
  single compare-and-branch protects the hot path; keeping the slow lock path out of line lets
  `getc`/`putc` inline without bloating every call site.
- **Evidence:**
  - `src/ctype/wcwidth.c:13-14` and `src/ctype/iswprint.c:7-13` ("optimized heavily to make hot
    paths for the expected printable characters").
  - `src/multibyte/mbrtowc.c:24`: ASCII returns at once.
  - `src/string/strstr.c:140-153`: needles of 1-4 bytes handled before two-way.
  - `src/time/__year_to_secs.c:3-11`: fast path for years in range.
  - `src/time/__tz.c:138`: return when `TZ` unchanged.
  - `src/locale/iconv.c:258`: `if (c < 128) break;`.
  - `src/internal/libm.h:90-97`: `predict_true`/`predict_false` with the comment "so hot path can be
    better optimized".
  - `src/math/exp.c:79` and `src/math/sqrt.c:31-32`: one unsigned range compare gates every rare
    input (`top - 0x001 >= 0x7ff - 0x001`); search: 16 `src/math` files use `predict_false`.
  - `src/thread/pthread_mutex_lock.c:5-7`: normal-type CAS before the general path.
  - `src/thread/pthread_once.c:41-46`: load equals 2, barrier, return.
  - `src/stdio/getc.h:4-22`: `__noinline__ locking_getc` and `static inline do_getc`; used by
    `src/stdio/fgetc.c:6`.
- **Check:** in a function with a cheap common case and an expensive general case, the cheap test
  comes first. A violation is a general algorithm or full validation run for every input, a series of
  `isnan`/`isinf` calls before the hot path, or an inline function that contains the contended path.
- **Applies when:** input distributions are skewed and the fast test is cheap.
- **Don't apply when:** inputs are uniform (the extra branch mispredicts), or the fast path would
  duplicate subtle logic that could diverge.
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-PRF-003: Scan strings a word at a time with the `HASZERO` bit trick, and only after an alignment loop, so no read crosses into a word beyond the terminator.

- **Rationale:** aligned word reads cannot cross a page boundary, so reading past the terminator within
  the same word cannot fault, and the scan does a fraction of the iterations.
- **Evidence:**
  - `src/string/strlen.c:5-8,16-17`: `HASZERO` defined, alignment loop, then the word loop.
  - `src/string/memchr.c:16-21`: alignment, then `HASZERO(*w^k)`.
  - `src/string/strchrnul.c:18-21`: the same.
  - `src/string/stpcpy.c:16-20`: only when source and destination share alignment.
  - `src/multibyte/mbsrtowcs.c:43-48`: ASCII run test on aligned 32-bit words.
  - Search: `HASZERO` in 7 files, all in `src/string`.
- **Check:** any multi-byte read in a scan is preceded by an alignment loop. A violation is a word read
  from an arbitrary `char *`.
- **Applies when:** hot string scans on large inputs.
- **Don't apply when:** memory-safety tools must run clean without suppressions, or inputs are tiny.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-specific

### MUSL-PRF-004: Before a futex wait, spin a bounded number of times (100) only while nobody is already waiting, and track waiters so the release path makes a wake syscall only when someone waits.

- **Rationale:** short critical sections resolve without a syscall; spinning stops once there are
  waiters, avoiding unfairness and wasted CPU; uncontended unlock stays syscall-free.
- **Evidence:**
  - `src/thread/__wait.c:5-11`: spin while `!*waiters`, then increment `waiters` and wait.
  - `src/thread/pthread_mutex_timedlock.c:70-71`, `src/thread/pthread_rwlock_timedrdlock.c:10-11`,
    `src/thread/sem_timedwait.c:16-18`: the same 100-spin guard.
  - `src/thread/pthread_mutex_unlock.c:47-48`: wake only `if (waiters || cont<0)`.
  - `src/thread/sem_post.c:19`: conditional wake.
  - Search: `spins` in 6 files, all in `src/thread`.
- **Check:** blocking primitives have a bounded, waiter-aware spin; release paths test for waiters
  before waking. A violation is an unbounded spin, spinning while waiters exist, or an unconditional
  wake.
- **Applies when:** building futex-style primitives on multicore systems.
- **Don't apply when:** uniprocessor targets, or real-time constraints where spinning is harmful.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-PRF-005: Make the allocator avoid touching memory it does not need: skip zeroing memory known to be fresh from mmap, memset only non-zero pages of large blocks, and activate slots only up to the next page boundary.

- **Rationale:** resident memory, not virtual size, is what costs. Fresh anonymous mappings are
  already zero, and touching them faults in every page.
- **Evidence:**
  - `src/malloc/calloc.c:7-25`: `mal0_clear` scans back and stops `memset` at all-zero pages.
  - `src/malloc/calloc.c:41-44`: skips zeroing when `__malloc_allzerop(p)` says the block is fresh.
  - `src/malloc/mallocng/malloc.c:382-387`: `is_allzero` true for individually mapped groups.
  - `src/malloc/oldmalloc/malloc.c:347-350`: `__malloc_allzerop` true for mmapped chunks.
  - `src/malloc/mallocng/malloc.c:141-161`: "activate more slots … only as a last resort … avoids
    touching & dirtying as-yet-unused pages", then the 4 KiB loop.
  - `src/malloc/mallocng/malloc.c:256`: initial `active_idx` limited to the first page.
  - `src/malloc/mallocng/free.c:117-127`: whole freed pages optionally returned with `MADV_FREE`.
- **Check:** in zeroing allocators, pools and arenas, see whether fresh-from-OS memory is detected and
  whether initialisation touches the whole reservation. A violation is an unconditional memset of a
  freshly mapped region or up-front initialisation of a whole arena.
- **Applies when:** writing allocators or caches in memory-sensitive processes.
- **Don't apply when:** memory is recycled without zeroing guarantees, the target has no MMU, or
  memory is pre-faulted on purpose (real-time, mlock).
- **Strength:** local
- **Basis:** both (comment at `src/malloc/mallocng/malloc.c:141-144`)
- **Transfer:** C-family

### MUSL-PRF-006: Write FMA and non-FMA evaluation as alternative `#if __FP_FAST_FMA` paths, and leave table fields that only the non-FMA path needs out of the FMA build.

- **Rationale:** with hardware FMA one instruction gives the exact residual; without it the code needs
  split tables. Choosing at compile time keeps both builds lean.
- **Evidence:**
  - `src/math/log.c:89-95`: `__builtin_fma(z, invc, -1.0)` versus a split using `T2[i].chi`.
  - `src/math/log_data.h:21-25`: `tab2` exists only `#if !__FP_FAST_FMA`.
  - `src/math/pow.c:60-62,83-85,331-333`: three FMA/non-FMA pairs.
  - Search: `__FP_FAST_FMA` in 7 files, all in `src/math` (log, log2, pow and their data files).
- **Check:** code that needs an exact product has a hardware-FMA path, and the fallback's extra data is
  conditional too.
- **Applies when:** error-compensated floating-point code that must run on targets with and without FMA.
- **Don't apply when:** FMA is guaranteed on every target.
- **Strength:** local
- **Basis:** practised
- **Transfer:** C-family

### MUSL-PRF-007: Send independent DNS queries to all nameservers at once and accept the first valid answer for each, instead of trying servers or record types one after another.

- **Rationale:** total latency is the slowest single round trip rather than the sum, and a dead
  nameserver does not add a full timeout to every lookup.
- **Evidence:**
  - `src/network/lookup_name.c:156-171`: A and AAAA queries built together, IDs made distinct at
    164-166, sent in one `__res_msend_rc` call.
  - `src/network/res_msend.c:184-191`: "Query all configured namservers in parallel".
  - `src/network/res_msend.c:219-224,243-249`: replies matched to queries by ID and kept as they
    arrive; a later duplicate is ignored (`if (alens[i]) continue;`).
- **Check:** in lookup code with several servers or independent queries, see whether they run in
  sequence with per-server timeouts. A violation is a loop of query, wait, next server.
- **Applies when:** querying replicated services with idempotent requests.
- **Don't apply when:** requests have side effects, or servers must not see duplicate load.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## DOC: Comments and documentation

### MUSL-DOC-001: Comment only what the code cannot show (a hazard, an ordering constraint, a standards requirement or gap, a deliberate departure, a kernel or toolchain bug, a safety argument), and give thin wrappers and ordinary functions no comments or header blocks.

- **Rationale:** the code is terse and meant to be read; the standard documents the interface. Each
  comment names what a maintainer would otherwise undo or break, and departures from a specification
  are marked where they happen so an auditor can tell a choice from a bug.
- **Evidence:**
  - `src/exit/exit.c:32-36`: why a custom lock handles concurrent or recursive `exit`.
  - `src/exit/abort.c:13-17`: why the lock-and-reraise sequence is needed.
  - `ldso/dynlink.c:597-600`: "A huge hack: …" with the reason.
  - `src/thread/pthread_create.c:79-82`: wait for vmlock "before any locks are taken, to avoid lock
    ordering issues".
  - `src/thread/synccall.c:52-57`: why signals are blocked in two steps.
  - `src/signal/sigaction.c:72-74`: why `SIGABRT` changes need a lock.
  - `src/process/posix_spawn.c:142-145`: why `F_DUPFD_CLOEXEC` is not used.
  - `src/stdio/fflush.c:36`: "If reading, sync position, per POSIX".
  - `src/stdio/vfprintf.c:447-449`: why overflow stops output.
  - `src/string/memset.c:9-11`: the safety argument for the branch-minimal fill.
  - `src/mman/mmap.c:33`: "Fixup incorrect EPERM from kernel".
  - `src/ipc/semget.c:9-12`: the kernel uses the wrong type.
  - `src/fcntl/posix_fadvise.c:7-9`: arguments reordered on some archs.
  - `src/time/asctime_r.c:16-22`: ISO C requires the crash behaviour.
  - `src/locale/setlocale.c:18-22`: why the serialisation format may change.
  - `src/regex/regcomp.c:549,553`: "extension:" and "not supported" at the departure.
  - `src/crypt/crypt_sha512.c:233-236`: "this is a deviation from the reference".
  - `src/crypt/crypt_md5.c:181`: "key limit is not part of the original design, added for DoS protection".
  - Contrast: `src/unistd/chdir.c:1-7`, a one-line wrapper with no comment.
  - Search: of 662 `.c` files of 12 lines or fewer, 45 contain any comment; of 1064 `.c` files outside
    the imported-code folders (math, complex, crypt, regex), 2 begin with a comment, so there are no
    per-file or per-function header blocks.
- **Check:** a comment that paraphrases the next line, a header block restating the man page, a
  non-obvious ordering, workaround or departure from a standard with no comment at the site, or an
  ordering-sensitive lock or signal-mask sequence with no stated hazard, is a violation.
- **Applies when:** code that implements a published specification and is maintained by readers
  fluent in it.
- **Don't apply when:** the code is the only specification (an original API needs interface docs),
  or the readers are new to the domain.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### MUSL-DOC-002: Define a non-trivial protocol, algorithm, data format or grammar in a block comment at the top of the file or immediately before the code it governs.

- **Rationale:** the protocol or grammar is the specification of the terse code below it; the reader
  needs the meaning of each state or table field before reading the CAS loops or the parser, and
  reviewers check the code against it.
- **Evidence:**
  - `src/thread/__lock.c:3-6`: lock-word states.
  - `src/thread/pthread_cond_timedwait.c:3-6`: waiter objects and their ownership.
  - `src/aio/aio.c:19-22`: the threads-based AIO design and its locking.
  - `src/thread/pthread_once.c:13-17`: four control states, just before the CAS loop.
  - `src/locale/pleval.c:5-9`: the plural-expression grammar.
  - `src/search/hsearch.c:6-13`: open addressing, probing and failure state.
  - `src/prng/random.c:6-10`: the generator and its departure from BSD seeding.
  - `src/locale/iconv.c:31-36`: the charmap encoding.
  - `src/search/tsearch.c:14-18`: rotation diagrams before the rebalance code.
  - `src/regex/regcomp.c:513-517`: the bracket grammar; `src/regex/regcomp.c:775-779`: the BRE grammar.
  - `src/regex/fnmatch.c:1-5`: the "Sea of Stars" matching algorithm.
- **Check:** a file implementing a custom lock, lock-free protocol, parser, hash table or packed
  format has a comment enumerating states, grammar or layout. A violation is magic constants in a
  protocol defined nowhere, or a parser whose accepted language can be found only by reading the code.
- **Applies when:** a file encodes a design a reader must know before the code makes sense.
- **Don't apply when:** thin wrappers, code that uses standard primitives in standard ways, or a
  parser generated from a grammar file (that file is the documentation).
- **Strength:** core
- **Basis:** both
- **Transfer:** any language

### MUSL-DOC-003: Keep an imported file's upstream notice intact with a provenance line (`/* origin: FreeBSD <path> */`, the upstream file name, or the upstream copyright and SPDX line), and add a short attributed note when the file was changed for musl.

- **Rationale:** licence obligations and the upstream source stay traceable file by file, and a reader
  comparing with upstream knows differences are deliberate. musl's own files carry no header comment,
  so the presence of one marks imported code.
- **Evidence:**
  - `src/math/sin.c:1-3`: origin line, then the Sun notice.
  - `src/math/__sinl.c:1-2`: two origin lines for the merged ld80 and ld128 upstreams.
  - `src/complex/ctanh.c:1-2`: FreeBSD origin, then the BSD licence.
  - `src/math/exp.c:1-6`: "Copyright (c) 2018, Arm Limited. SPDX-License-Identifier: MIT".
  - `src/math/sqrt.c:1`: a musl-original file starts straight with `#include`.
  - `src/crypt/crypt_blowfish.c:1-3`: "Modified by Rich Felker … for inclusion in musl libc" above the
    original header.
  - `src/crypt/crypt_des.c:1-7`: musl changes summarised above the upstream headers.
  - `src/regex/regerror.c:9-10`: "Converted to single string by Rich Felker …, 27 Feb 2006".
  - `src/regex/tre.h:1-6`: TRE licence header kept, naming the upstream file `tre-internal.h`.
  - `src/regex/regexec.c:49-51`: banner "from tre-match-utils.h" where upstream files were merged.
  - `src/crypt/crypt_md5.c:1-6`: design origin and "based on the code in freebsd".
  - Search: 83 files carry `origin:` lines (68 math, 15 complex); 28 carry the Arm Limited notice.
- **Check:** every file with an external copyright names its upstream, and a modified import says who
  changed it and how. A violation is a stripped header, a third-party notice with no origin, or heavy
  local changes with no note.
- **Applies when:** vendoring code from several upstreams under different licences.
- **Don't apply when:** all code is original, or project policy requires a header in every file.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-DOC-004: Annotate each numeric constant with its exact bit pattern and each approximation with its error bound, and decode magic thresholds in a trailing comment.

- **Rationale:** decimal literals round-trip only by trust; the hex comment pins the exact value. A
  stated error bound turns a polynomial into a checkable claim, and `/* |x| < 2**-26 */` explains a
  bare `0x3e500000`.
- **Evidence:**
  - `src/math/__sin.c:45-50`: `S1 = -1.666…e-01, /* 0xBFC55555, 0x55555549 */` and the rest.
  - `src/math/__sin.c:29-30`: the polynomial error bound `<= 2^-58`.
  - `src/math/expf.c:13-21`: "ULP error: 0.502 (nearest rounding.)" and the relative error.
  - `src/math/pow.c:14-18`: "Worst-case error: 0.54 ULP".
  - `src/math/sin.c:57`: `/* |x| < 2**-26 */`.
  - `src/math/expf.c:47`: `/* x > log(0x1p128) ~= 88.72 */`.
- **Check:** any literal longer than about six significant digits, or any bit-pattern threshold, has a
  comment giving its exact value or meaning; any approximation states its error.
- **Applies when:** code with numeric constants, tables or approximations.
- **Don't apply when:** constants are self-evident (0, 1, 2).
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-DOC-005: Mark every known gap in shipped code with `FIXME` or `TODO` at the site, stating the problem unless the marker sits on an obvious stand-in.

- **Rationale:** limitations stay visible to anyone who reads or greps the file. In maths, a
  lower-precision stand-in keeps the API complete on every target while the marker records the debt.
- **Evidence:**
  - `src/internal/floatscan.c:236`: "FIXME: find a way to compute optimal sh".
  - `src/math/expl.c:122-127`: `// TODO: broken implementation to make things compile`, calling `exp`.
  - `src/complex/csqrtl.c:3-6`: `//FIXME` on a stand-in calling `csqrt`.
  - `src/complex/casin.c:3`: `// FIXME` on a naive formula.
  - `src/locale/wcscoll.c:5`: "FIXME: stub".
  - `src/locale/locale_map.c:67`: "FIXME: add a default path?".
  - `src/time/__tz.c:384-385`: "may be broken if DST changes right at year boundary?".
  - `src/time/strptime.c:217`: "is this supposed to be an error?"; `src/time/strptime.c:260` is a bare
    `//FIXME` on non-obvious code, which falls short.
  - `src/network/lookup_name.c:285-288`: FIXME where the RFC is ambiguous, with the reason.
  - Search: `FIXME`/`TODO` in files of complex (14), math (20), locale (2), time (2), internal,
    network, regex and fenv; 15 `src/math` files carry "TODO: broken implementation".
- **Check:** grep for the markers. Every known stub or stand-in has one, and a marker on non-obvious
  code states the problem. A violation is an unmarked stub, or a bare marker whose problem cannot be
  seen from the surrounding code.
- **Applies when:** shipping with known limitations or interim implementations.
- **Don't apply when:** a wrong answer is worse than a link error (security, money), or an issue
  tracker is linked from the code.
- **Strength:** core
- **Basis:** practised
- **Transfer:** any language

### MUSL-DOC-006: Comment each non-obvious build flag or configure check with the hazard it prevents, citing the toolchain bug where there is one.

- **Rationale:** build flags outlive anyone's memory of why they were added; a recorded reason,
  especially a bug number, tells a later maintainer when a flag can safely go.
- **Evidence:**
  - `configure:358-364`: `-fno-strict-aliasing`, citing GCC bug 107107.
  - `configure:507-516`: `-ffunction-sections`, citing gas pr 18561 and gcc pr 66609, 68178.
  - `configure:387-392`: `--noexecstack`, with the executable-stack exposure.
  - `configure:599-603`: `--no-undefined`, because libc.so would crash during relocation.
  - `Makefile:1-8`: header saying to override in `config.mak` and not edit the file.
- **Check:** look for compiler or linker flags with no comment explaining what breaks without them.
- **Applies when:** a build carries flags that work around toolchain behaviour.
- **Don't apply when:** the flag is self-explanatory (`-pipe`, `-g` under `--enable-debug`).
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

## TST: Testing and debug support

### MUSL-TST-001: Give debuggers a rendezvous: publish a state struct through the program's `DT_DEBUG` entry and call an exported empty function after every change to the loaded-object list, with the state marked in-change or consistent around it.

- **Rationale:** gdb sets a breakpoint on `_dl_debug_state` and reads `r_debug` to follow libraries.
  musl keeps this hook although nothing in libc needs it.
- **Evidence:**
  - `ldso/dynlink.c:50-56,147,160`: `struct debug` and the exported `_dl_debug_addr`.
  - `ldso/dynlink.c:1625-1629`: empty `dl_debug_state` weak-aliased to `_dl_debug_state`.
  - `ldso/dynlink.c:2062-2067`: filled and signalled at startup.
  - `ldso/dynlink.c:2115-2116` and `:2213-2214`: `RT_ADD` and `RT_CONSISTENT` around every `dlopen`.
  - `ldso/dynlink.c:1989-2000`: pointer stored in the app's `DT_DEBUG` entry, direct or indirect per arch.
- **Check:** a loader or plugin registry publishes its list and signals changes through a stable
  breakpoint symbol. A violation is a list change with no notification point.
- **Applies when:** writing loaders, plugin hosts or runtimes that debuggers must follow.
- **Don't apply when:** no external tool needs to observe the state.
- **Strength:** local
- **Basis:** practised
- **Transfer:** any language

### MUSL-TST-002: After computing each password hash, run a built-in known-answer test from the same scope and return failure unless both the real computation and the self-test succeed.

- **Rationale:** stated in the code: a miscompiled hash (compiler bug, optimisation difference) is
  caught on the production build where external tests may never run, and the second call overwrites
  the first call's secret-bearing stack frame more reliably than an elidable `memset`.
- **Evidence:**
  - `src/crypt/crypt_blowfish.c:728-736`: "Please preserve the runtime self-test. It serves two
    purposes at once".
  - `src/crypt/crypt_blowfish.c:766-772`: both calls "from the same scope such that they likely use
    the same stack locations".
  - `src/crypt/crypt_des.c:1002-1013`: the same reasoning and structure.
  - `src/crypt/crypt_md5.c:279-283`, `src/crypt/crypt_sha256.c:316-320`,
    `src/crypt/crypt_sha512.c:365-369`: "self test and stack cleanup", returning `"*"` on mismatch.
  - All five hash back-ends (DES, MD5, SHA-256, SHA-512, Blowfish) follow it.
- **Check:** each credential-hashing entry point runs a fixed vector through the same internal routine
  after the real computation, compares with a constant, and fails closed. A violation is a hash
  routine with no self-check, or secret stack data left with only an elidable `memset`.
- **Applies when:** security-critical algorithms where silent miscomputation is costly and the test is
  cheap relative to the work.
- **Don't apply when:** the self-test would dominate run time, or secure zeroing plus a CI suite that
  runs on the production build already cover both concerns.
- **Strength:** local
- **Basis:** both
- **Transfer:** any language

### MUSL-TST-003: Generate debugger unwind information for hand-written assembly with a build-time preprocessor enabled only in debug builds, instead of annotating each assembly file by hand.

- **Rationale:** assembly stays readable and free of CFI clutter, and backtraces through it still work
  when debugging. The preprocessor runs only if the flags, a per-arch script and the assembler all
  support it.
- **Evidence:**
  - `configure:420-429`: `ADD_CFI=yes` only if `-g` is in effect, `tools/add-cfi.$ARCH.awk` exists,
    and the assembler accepts `.cfi_*` directives.
  - `Makefile:137-141`: `AS_CMD` pipes `.s` sources through `add-cfi.common.awk` and
    `add-cfi.$(ARCH).awk` before assembling.
  - `tools/add-cfi.x86_64.awk:1-5`: emits `.cfi_sections .debug_frame`, "don't put CFI data in the
    .eh_frame ELF section (which we don't keep)".
- **Check:** in a project with hand-written assembly, debug builds give usable backtraces through it
  without hand-maintained CFI in every file.
- **Applies when:** a project has a modest amount of hand-written assembly that developers sometimes
  debug.
- **Don't apply when:** there is no assembly, or a tool that already emits CFI generates it.
- **Strength:** local
- **Basis:** both
- **Transfer:** C-family
