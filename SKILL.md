---
name: build-from-existing
description: >-
  Build a non-trivial design from work that already exists. Survey how other
  people solved each part of the task, which parts of this codebase already do
  those jobs, and which open-source skills on GitHub already specify them.
  Download the matching skills into a temporary folder. Deliver a
  diagram-heavy approach assembled from those maps. Use when the user asks how
  to build, design, or architect something, when planning a feature, or before
  implementing a change that adds behavior. A one-line fix, typo, rename, or
  formatting change does not need this skill.
---

# Build from existing

Existing means three things. Borrow from implementations other people have already shipped for similar problems. Reuse the patterns and systems already in this codebase, and extend those systems. Download open-source skills from GitHub and reuse the procedures they already contain.

Survey every part on each map. When a part shows up on more than one map, the composed diagram cites each source it uses and says which mechanism it follows.

The deliverable is a diagram-heavy approach. Implement it only when the user asked for implementation. When you implement, carry out the composed approach.

## Order

1. Read the task and split it into parts. A part is a job that an outside implementation, this codebase, or an open-source skill may already do.
2. Read [references/survey.md](references/survey.md) and [references/skills.md](references/skills.md). Build the outside map, the inside map, and the skill map before any design. Open real pages for the outside map. Open this codebase for the inside map. Search GitHub and download skills into a temporary folder for the skill map.
3. Read [references/diagrams.md](references/diagrams.md). Draw the outside map, the inside map, the skill map, and one composed approach.
4. Read [references/new-box.md](references/new-box.md). Every box in the composed approach comes from one of the three maps, or it is marked new and passes that test.
5. Read [examples/pass.md](examples/pass.md) and [examples/fail.md](examples/fail.md). Match the passing shape. The failing shapes are rejected.
6. Deliver the diagrams. Stop, unless the user asked to implement. When they did, complete the task from the composed approach.

## Checklist

Copy this and keep it current while you work.

```
Build-from-existing progress:
- [ ] Task split into parts
- [ ] Outside map: each part has opened sources, or an explicit thin search
- [ ] Inside map: each part has a codebase path, a reuse note, or an explicit miss
- [ ] Skill map: each part has a skill downloaded from GitHub and read, or an explicit thin search
- [ ] Diagrams drawn from all three maps
- [ ] Every composed box cites an outside source, an inside path, or a downloaded skill, or is marked new
- [ ] Each new box names the existing piece from one of the three maps, the job it cannot do, and where that limit was read
- [ ] Answer checked against examples/pass.md and examples/fail.md
```

## What the answer contains

The answer is the pictures, in this order.

1. The outside map. Who already does each part, where those implementations diverge, and which mechanism to borrow.
2. The inside map. A structured list: the part of this codebase, what it does, how to reuse it.
3. The skill map. Which open-source skills you downloaded, what each file says, and which procedure to follow.
4. One composed approach. A diagram of the task built from those three maps, with each borrowed piece citing the page, the path, or the skill it came from.

A name you remember, a file you did not open, a skill you did not download, and a system invented beside one that already does the job do not belong in the pictures.
