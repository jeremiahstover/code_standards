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
| `standards/<codebase>/` | That codebase's standards set (not started) |

## Scope

The analysis reads the source code as it stands at the version listed in `inventory.md`. Git
history is out of scope for now.
