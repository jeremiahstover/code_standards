# Rule schema

Every standards set uses this format, so that the sets can be compared later and an auditor can work
from any of them the same way.

## Rule IDs

`<CODEBASE>-<CONCERN>-<NNN>`, for example `LUA-ERR-003`. Numbers are assigned in order within each
concern and never reused.

## Concerns

The same fixed list for every codebase. A set may leave a concern empty.

| Code | Concern | Covers |
|---|---|---|
| MOD | Module structure | How code is split into files, what goes in headers, visibility, dependency direction between modules |
| NAM | Naming | Prefixes, case, how names tell their scope, abbreviation habits |
| API | Interface design | Shape of public and internal functions: arguments, return values, ownership at the boundary, stability |
| ERR | Error handling | How failures are signalled, propagated and recovered from, and cleanup on failure |
| MEM | Memory and ownership | Allocation, freeing, who owns what, lifetimes, allocator abstraction |
| TYP | Types and data layout | Struct design, tagged unions, integer types and widths, packing |
| MAC | Macros and preprocessor | What macros are used for, how they are written safely, conditional compilation |
| PRT | Portability and configuration | Isolating platform and compiler differences, build-time configuration points |
| INV | Invariants and assertions | How assumptions are stated and checked, in debug and in release builds |
| CTL | Function shape and control flow | Function length, early returns, goto use, loops, switch dispatch |
| STA | State and reentrancy | Global state, context objects, thread safety, reentrancy |
| LIM | Limits and input validation | Overflow guards, size limits, checking untrusted input |
| PRF | Performance idioms | Fast paths, caching, avoiding allocation, hot loop shape |
| DOC | Comments and documentation | What gets commented, comment style, where documentation lives |
| TST | Testing and debug support | Test harness design, internal checking hooks, how the code supports being tested |

## Fields

Each rule has every field below. Write "none" rather than leaving one out.

```markdown
### LUA-ERR-003: <rule as one imperative sentence>

- **Rationale:** why the codebase does this: the problem it prevents or the property it buys.
- **Evidence:** at least two `file:line` references at the analysed commit, each with a few words on
  what it shows. Rules marked "core" cite at least three, from different modules.
- **Check:** how an auditor tells whether other code follows the rule: what to look for, and what a
  violation looks like.
- **Applies when:** the conditions under which the rule is worth adopting.
- **Don't apply when:** the conditions under which adopting it would be a mistake.
- **Strength:** `core` (held across the whole codebase) or `local` (one module or area).
- **Basis:** `stated` (written down in comments, headers or the project's documentation),
  `practised` (seen in the code but never stated), or `both`.
- **Transfer:** `C-specific`, `C-family` (C, C++ and similar systems languages), or `any language`
  (the idea carries over to languages such as PHP or Python).
```

## What counts as a rule

- It is **checkable**: two reviewers looking at the same code would agree whether it complies.
- It is **deliberate**: the code follows it consistently, or a comment states it. One occurrence is
  an observation, not a rule.
- It is **specific**: "handle errors carefully" is not a rule; "report every error through one
  function that never returns" is.
- It reflects **this codebase only**. A rule that every competent C project follows is kept only when
  this codebase does it in a recognisable way of its own.
