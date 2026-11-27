---
name: build-from-existing
description: >-
  Build a non-trivial design from work that already exists. Survey how other
  people solved each part of the task, then survey the parts of this codebase
  that already do those jobs, and deliver a diagram-heavy approach assembled
  from those two maps. Use when the user asks how to build, design, or
  architect something, when planning a feature, or before implementing a
  change that adds behavior. A one-line fix, typo, rename, or formatting
  change does not need this skill.
---

# Build from existing

Existing means two things. Borrow from implementations other people have already shipped for similar problems. Reuse the patterns and systems already in this codebase, and extend those systems.

The deliverable is a diagram-heavy approach. Implement it only when the user asked for implementation.

## Order

1. Read the task and split it into parts. A part is a job that someone may already have solved, or that this codebase may already do.
2. Read [references/survey.md](references/survey.md). Open real pages, real repositories, and real papers. Build the outside map: for each part, how other people solved it.
3. Still following [references/survey.md](references/survey.md), read this codebase. Build the inside map: part, what it does, how to reuse it.
4. Read [references/diagrams.md](references/diagrams.md). Draw the outside map, the inside map, and one composed approach.
5. Read [references/new-box.md](references/new-box.md). Every box in the composed approach comes from the outside map or the inside map, or it is marked new and passes that test.
6. Read [examples/pass.md](examples/pass.md) and [examples/fail.md](examples/fail.md). Match the passing shape. The two failing shapes are rejected.
7. Deliver the diagrams. Stop, unless the user asked to implement.

## Checklist

Copy this and keep it current while you work.

```
Build-from-existing progress:
- [ ] Task split into parts
- [ ] Outside map: each part has opened sources, or an explicit thin search
- [ ] Inside map: each part has a codebase path, a reuse note, or an explicit miss
- [ ] Diagrams drawn from those maps
- [ ] Every composed box cites an outside source or an inside path, or is marked new
- [ ] Each new box names the existing piece, the job it cannot do, and where that limit was read
- [ ] Answer checked against examples/pass.md and examples/fail.md
```

## What the answer contains

The answer is the pictures, in this order.

1. The outside map. Who already does each part, where those implementations diverge, and which mechanism to borrow.
2. The inside map. A structured list: the part of this codebase, what it does, how to reuse it.
3. One composed approach. A diagram of the task built from those two maps, with each borrowed piece citing the page or the path it came from.

A name you remember, a file you did not open, and a system invented beside one that already does the job do not belong in the pictures.
