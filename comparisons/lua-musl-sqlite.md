# Lua, musl and SQLite compared

This brings together the three standards sets extracted so far:
[Lua](../standards/lua/STANDARDS.md) (144 rules), [musl](../standards/musl/STANDARDS.md) (148) and
[SQLite](../standards/sqlite/STANDARDS.md) (137). Each set was extracted independently. This
comparison works only from the finished sets, building on the pairwise comparisons
[lua-musl.md](lua-musl.md), [sqlite-musl.md](sqlite-musl.md) and [sqlite-lua.md](sqlite-lua.md).

It is the last comparison written as prose. The full principle-by-codebase table, with rule IDs
for every cell, is in [matrix.md](matrix.md). Later codebases are compared by adding a column
there.

## What all three hold

25 principles appear in all three sets, mostly as core rules, though one codebase's rule is
sometimes local. Grouped:

- **Boundaries.** Errors change form once, at the public boundary (P01). Callers get opaque
  handles (P02). Visibility is declared and names show their layer (P14). Fixed suffixes state a
  variant's contract (P15).
- **Failure.** A failed operation leaves the structure as it was (P03). The first error is latched
  (P25). The error path doesn't need the resource that ran out (P26).
- **Input and limits.** Overflow is ruled out before the arithmetic (P05). Every limit is named
  and explained (P07). Outside data is hostile (P08). Input-driven depth is capped (P09). Bytes are
  handled as unsigned values (P10).
- **Portability.** Platforms arrive as capabilities with defaults (P11). Removing a feature leaves
  call sites unchanged (P12). Contracts are checked at compile time (P27), and relationships
  between constants are asserted (P28).
- **Structure.** One implementation with thin wrappers (P16). Published interfaces never break
  (P17). The host controls allocation (P18). One lifetime means one allocation (P19). Mutable
  state has one known home (P21). No lock is held across foreign code (P22). The common case comes
  first (P24).
- **Comments.** Unusual code cites its cause (P29), and abandoned approaches are recorded where
  someone would retry them (P30).

These hold across an interpreter, a system C library and a database engine: different purposes,
error models, build systems and testing cultures. They are the strongest candidates so far for
recommendations to any project.

## Where two agree and one differs

Most splits follow one pattern: **Lua and SQLite on one side, musl on the other.**

| Question | Lua and SQLite | musl |
|---|---|---|
| Internal assertions | Many, debug builds only (P32) | None |
| An impossible state in release builds | Return a harmless result | Crash at once |
| Tests | In the tree, with a harder test build (P34, P35) | Not in the tree |
| Comments | A contract on every function, a comment on every field (P36, P37) | Only what the code cannot show |
| Configuration | Tunable through `#if !defined` defaults | No `config.h` at all |
| Source unit | Modules, buildable as one file | One function per file |

The pattern has a clear cause. Lua and SQLite are embeddable engines that define their own
interfaces. Nobody else specifies their behaviour, so they write the contracts down, assert them,
and test them in-house. musl implements interfaces that the C and POSIX standards already define
and document. Its contracts live outside the code, its test suite is a separate project, and its
priority is to stay small and fail safe.

The one split that runs the other way is cleanup:

| Question | musl and SQLite | Lua |
|---|---|---|
| Cleanup | `goto` to one exit label (P38) | Never `goto` for cleanup; errors unwind with `longjmp` |

This follows from the error model alone. Code that returns error codes gathers its exits at one
label, and code that unwinds relies on protected calls and finalizers.

## What this means for audits

- **Recommend the 25 shared principles freely.** Each is held by three unrelated, highly regarded
  codebases, and none depends on C. The matrix gives the rule IDs to read for the details.
- **For a two-way split, find out which side the target is on before recommending.**
  - Does the target define its own interface, or implement one someone else documents?
  - Does it have a debug build and a test harness that would exercise assertions?
  - Does it return error codes or raise exceptions?

  These answers decide whether Lua and SQLite's practices fit, or musl's. PHP and Python targets
  raise exceptions, so on cleanup they sit with Lua: `finally` and context managers, not a single
  exit label.
- **Principles held by only one codebase stay in that codebase's set.** They are not shown in
  the matrix until a second set shares them.
