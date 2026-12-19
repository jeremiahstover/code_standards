# Extraction procedure

The same steps for every codebase. The output is `standards/<codebase>/STANDARDS.md`, written in the
format set out in [rule-schema.md](rule-schema.md).

## Independence

A standards set is extracted from its codebase alone. Nobody working on it reads another codebase's
set or applies knowledge of another codebase. Comparisons across sets are a separate step.

## Inputs

- The source code at the version and commit recorded in [../inventory.md](../inventory.md).
- The project's own documentation that ships with the source (manual, README, header comments).
- Git history is out of scope.

## Steps

1. **Divide into areas.** Split the core code into areas of roughly 5–7K lines, each a coherent
   group of modules (for example: VM, memory and GC, compiler, public API, libraries, testing).
   Record the split in the set's front matter.
2. **Extract per area.** One reader per area, each in a fresh context, reads every file in its area
   in full and writes candidate rules in the schema, covering every concern it finds evidence for.
   Readers note where a pattern seems to reach beyond their area, but do not go and confirm it.
   Where an area is too large or too repetitive to read whole (hundreds of variants of one
   function, generated tables, very large imported files), the brief names a representative
   sample to read in full; the reader states which files were sampled, and backs any claim about
   "all" or "every" file with a search across the whole folder. The set's front matter records
   which areas were sampled.
3. **Map the merge.** From the candidates' titles, write a merge map: for each final rule, its ID,
   subject, provisional strength, and the candidates it combines. A rule several areas found becomes
   one rule with their evidence pooled; one found in three or more areas is a candidate for `core`.
4. **Merge and verify.** Split the map by concern into groups of about 30 rules, one worker per
   group, each in a fresh context. Each worker writes its rules in full and opens **every**
   evidence reference in the source, correcting line numbers that are off and dropping references
   that do not show what the rule claims. A rule is `core` only when its verified evidence spans at
   least three modules in different areas; workers may search the source for more evidence, but
   never add rules that are not in the map.
5. **Spot-check.** The person assembling the set re-opens a sample of evidence across all groups
   and settles anything the workers flagged.
6. **Write the set.** One file, with front matter (codebase, version, commit, areas, date), a short
   overview of the codebase's character, then the rules by concern in the order of the schema's
   concern table.

## Front matter of a set

```markdown
# <Codebase> standards

| | |
|---|---|
| Version | ... |
| Commit | ... |
| Extracted | YYYY-MM-DD |
| Areas | area name: files, ... |
| Rules | N (core: X, local: Y) |
```
