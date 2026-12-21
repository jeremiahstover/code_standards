# code_standards

A reference for auditing code. It holds 1,594 checkable rules extracted from eight mature C
codebases with strong reputations: Lua, musl, SQLite, curl, nginx, redis, SDL and postgres.

Use it to hold another project up against practice that has already proven itself, and to make
recommendations that come with a reason, real source to point at, and a way to check compliance.
The project being audited doesn't have to be in C: 986 of the rules are marked as carrying over to
any language, PHP and Python included.

These are other projects' standards, not house rules. A rule here is a candidate to recommend, and
each one says when it should not be applied.

## Why this exists

I read code to learn from others' experience, but I never managed to make time to read as much or
as broadly as I wanted to. This project seeks to extract some of the hard-won wisdom, so I can gain
some of the benefit of their experience without spending the rest of my life reading others' code.

## Where to start

| You want to | Go to |
|---|---|
| Audit a project | [Running an audit](#running-an-audit) |
| Know what the best codebases agree on | [comparisons/matrix.md](comparisons/matrix.md), and the [short list](#what-all-eight-agree-on) below |
| Settle a design question, such as how errors should travel | "Choices that differ" in [the matrix](comparisons/matrix.md#choices-that-differ) |
| See how one codebase does things | "Character of the codebase" at the top of [its set](#the-sets) |
| Look up a single concern across every set | [Finding rules](#finding-rules) |
| Add a codebase | [Adding a codebase](#adding-a-codebase) |

## Running an audit

1. **Choose the sets.** Pick the one or two whose codebase is shaped most like the target, using
   [the table below](#the-sets). For a broad check with no obvious match, start from the matrix.
2. **Read the set's opening.** "Character of the codebase" explains what its rules serve. "Using
   this set in an audit" says which rules only work together and what the set doesn't cover.
3. **Shortlist from the rule index.** Each set opens with a one-line index of its rules. Take the
   core rules first, and local ones only where the target has a matching part.
4. **Filter each rule.** Drop it if **Transfer** excludes the target's language, or if **Applies
   when** and **Don't apply when** rule it out.
5. **Run the check.** **Check** says what to look for and what a violation looks like.
6. **Write the recommendation.** Cite the rule ID, the place in the target, and the **Rationale**.
   The matrix shows how many of the eight hold the same principle, which helps rank findings.

To hand the job to an AI assistant, fill in the brackets:

```text
Audit [target path] against [path to this repository]/[standards/sqlite/STANDARDS.md].
Concerns: [ERR, LIM]. Read the set's "Character" and "Using this set in an audit" sections first.
Skip any rule its Transfer, Applies when or Don't apply when excludes. For each finding give the
rule ID, the file:line in the target, what the rule's Check found, and the recommended change.
Report only; don't edit the target.
```

## Reading a rule

Every rule has the same fields. This is SQLITE-LIM-002, abridged:

> **SQLITE-LIM-002: Bound every quantity hostile input can grow (length, nesting depth, recursion,
> object count, ...) and write the attack or stack reason beside the limit.**
>
> - **Rationale:** defence in depth against stack exhaustion, integer overflow and denial of
>   service. The comment keeps the limit from being "simplified away".
> - **Evidence:** `src/prepare.c:917-930`: recursion limit enforced at prepare. *(and others)*
> - **Check:** for each recursive descent, growth loop and allocation sized by input, find an
>   explicit limit check before the work and a comment naming the threat.
> - **Applies when:** the code parses or executes externally supplied data or programs.
> - **Don't apply when:** inputs are generated internally and bounded by construction.
> - **Strength:** core · **Basis:** both · **Transfer:** any language

| Field | Values |
|---|---|
| Strength | `core`: evidence from at least three areas of the codebase. `local`: belongs to one area |
| Basis | `stated` in the project's comments or docs, `practised` in its code, or `both` |
| Transfer | `any language`, `C-family` or `C-specific` |

Evidence paths are relative to that codebase's source root, at the version in
[inventory.md](inventory.md).

## The sets

"Any language" counts the rules that carry over to targets outside C.

| Set | Look here when the target is | Rules | Core | Any language |
|---|---|---:|---:|---:|
| [lua](standards/lua/STANDARDS.md) | an interpreter, or a small library embedded in a host program | 144 | 65 | 83 |
| [musl](standards/musl/STANDARDS.md) | a library of small independent functions, or an implementation of a published standard | 148 | 67 | 74 |
| [sqlite](standards/sqlite/STANDARDS.md) | an embedded engine, a file format, or anything that needs exhaustive testing | 137 | 100 | 84 |
| [curl](standards/curl/STANDARDS.md) | a network client, or a library with a frozen public API and many build options | 120 | 77 | 70 |
| [nginx](standards/nginx/STANDARDS.md) | an event-driven server built from modules | 126 | 98 | 73 |
| [redis](standards/redis/STANDARDS.md) | an in-memory data server with an event loop, persistence or replication | 154 | 107 | 99 |
| [sdl](standards/sdl/STANDARDS.md) | a portability layer: one stable API over many platform backends | 161 | 83 | 101 |
| [postgres](standards/postgres/STANDARDS.md) | server infrastructure: memory regions, shared memory, locks, processes, configuration | 157 | 86 | 85 |
| [postgres-storage](standards/postgres-storage/STANDARDS.md) | a storage engine: pages, write-ahead log, transactions, indexes | 150 | 98 | 113 |
| [postgres-query](standards/postgres-query/STANDARDS.md) | a parser, planner or executor pipeline | 145 | 78 | 101 |
| [postgres-client](standards/postgres-client/STANDARDS.md) | a protocol client, or a command-line tool | 152 | 69 | 103 |

Coverage is partial where a codebase is large, so silence on a subject may only mean that part
wasn't read. curl covers libcurl's HTTP(S) path; nginx and redis cover their cores; all but
Lua, musl and SQLite were read for Linux. SDL and the four postgres sets state their limits in a
`SCOPE.md` beside the set.

## Finding rules

Rules are named `<CODEBASE>-<CONCERN>-<NNN>`, as in `LUA-ERR-003`. The postgres sets use the
prefixes `PG`, `PGSTORE`, `PGQUERY` and `PGCLIENT`. Every set uses the same fifteen concerns:

| | | |
|---|---|---|
| `MOD` module structure | `TYP` types and data layout | `STA` state and reentrancy |
| `NAM` naming | `MAC` macros and preprocessor | `LIM` limits and input validation |
| `API` interface design | `PRT` portability and configuration | `PRF` performance idioms |
| `ERR` error handling | `INV` invariants and assertions | `DOC` comments and documentation |
| `MEM` memory and ownership | `CTL` function shape and control flow | `TST` testing and debug support |

List every set's core rules for one concern:

```bash
rg --no-heading -N '^\| [A-Z]+-ERR-\d+ .*\| core \|$' standards
```

Print one rule in full:

```bash
awk '/^#/{p=0} /^### SQLITE-LIM-002:/{p=1} p' standards/sqlite/STANDARDS.md
```

## What all eight agree on

The matrix traces 86 principles across the codebases. These 14 are held by all eight, which makes
them the strongest starting point for any audit:

| # | Principle |
|---|---|
| P03 | A failed operation leaves the structure as it was |
| P05 | Overflow is ruled out before the arithmetic, by a guard that cannot overflow |
| P07 | Every limit is named, fits its type, and says why |
| P08 | Data from outside the program is hostile and checked at every read |
| P11 | Platform differences arrive as capabilities with defaults; generic code never asks where it runs |
| P12 | Removing a feature leaves its call sites unchanged |
| P14 | Visibility is declared, and names show their layer |
| P15 | A fixed suffix states a variant's contract |
| P16 | Behaviour lives in one implementation; variants are thin wrappers |
| P19 | An object and everything with its lifetime are one allocation |
| P21 | Mutable state has one known home |
| P22 | No lock is held across a call into foreign code, and re-entry is guarded |
| P27 | Contracts are checked at compile time where possible |
| P29 | Unusual code cites its cause beside it |

Each matrix row names the rules behind it, so a principle leads straight to its evidence and checks.

## How the rules were made

Each set comes from its codebase alone, never from another codebase or another set. Agreement in
the matrix is therefore something found afterwards, not something built in. Every evidence
reference was opened in the source and confirmed while its set was merged. The analysis reads the
source at one fixed version; git history is out of scope.

The practices are the work of the eight projects' authors, credited in [CREDITS.md](CREDITS.md).

**AI did the reading and writing.** The rules, comparisons and documentation were written by Claude,
Anthropic's AI model, directed by Jeremiah Stover and working to the procedure in
[method/extraction.md](method/extraction.md). The checking described above was done by AI too. In a
later check, 50 rules were drawn at random and one evidence reference from each was compared with
the source. All 50 pointed at the code or comment they describe. That tests the references, not
whether each rule is the best reading of its codebase.

### Corrections

Some of the 1,594 rules will be wrong or overstated. If you find one, please open an issue with the
rule ID, what is wrong, and the `file:line` that shows it. Corrections from people who work on
these projects are especially welcome.

### Adding a codebase

1. Record its size, version and core folders in [inventory.md](inventory.md).
2. Extract the set by [method/extraction.md](method/extraction.md), in the format of
   [method/rule-schema.md](method/rule-schema.md). If only part of the codebase is covered, add a
   `SCOPE.md`.
3. Add a column to [comparisons/matrix.md](comparisons/matrix.md), working from the finished set
   only.
4. Add the project's copyright and licence to [CREDITS.md](CREDITS.md).
5. Update this README: the counts, the table of sets, and the principles all codebases hold.

## Layout

| Path | Holds |
|---|---|
| `standards/<set>/STANDARDS.md` | The rules, one set per codebase (four for postgres) |
| `standards/<set>/SCOPE.md` | What a partial set covers and leaves out |
| `comparisons/matrix.md` | Principles against codebases, and the choices where they differ |
| `comparisons/*.md` (others) | Prose comparisons of Lua, musl and SQLite, which found the matrix's first rows |
| `method/` | The extraction procedure and the rule format |
| `inventory.md` | Each codebase's size, the version analysed, and what counts as its core |
| `CREDITS.md` | The eight projects, their copyright and licences, and who owns the quoted material |
| `LICENSE` | The full text of CC BY-SA 4.0 |

## Licence

Copyright (c) 2026 Jeremiah Stover. Licensed under
[Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0). You may share and adapt this work, commercially too, if you give credit, link to
the licence, say what you changed, and share any adapted version under the same licence. The full
text is in [LICENSE](LICENSE).

The licence covers only what was written for this repository. The short passages quoted from the
eight projects as evidence stay under their own terms, listed in [CREDITS.md](CREDITS.md).
