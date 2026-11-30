---
name: build-from-existing
description: >-
  Build a non-trivial design from work that already exists. Three sources
  count equally: implementations other people have shipped, the parts of this
  codebase that already do the job, and open-source skills downloaded from
  GitHub for this run. Survey all three, then deliver a diagram-heavy approach
  assembled from those maps. Follow a downloaded skill the same way you reuse
  a file you opened or a mechanism you borrowed from a page. Use when the user
  asks how to build, design, or architect something, when planning a feature,
  or before implementing a change that adds behavior. A one-line fix, typo,
  rename, or formatting change does not need this skill.
---

# Build from existing

Existing means three sources, and the three are equal. Borrow from implementations other people have already shipped for similar problems. Reuse the patterns and systems already in this codebase, and extend those systems. Download open-source skills from GitHub and reuse the procedures they already contain.

None of the three is a supplement to the others. A part covered by one map is still surveyed on the other two. A part that appears on more than one map stays tied to each of them, and the composed diagram says which mechanism it follows. Skipping the skill map is the same failure as skipping the outside map or the inside map.

The deliverable is a diagram-heavy approach. Implement it only when the user asked for implementation. When you implement, carry out the composed approach. A downloaded skill is followed the same way an inside file is extended and an outside mechanism is borrowed.

## Order

1. Read the task and split it into parts. A part is a job that an outside implementation, this codebase, or an open-source skill may already do.
2. Read [references/survey.md](references/survey.md) and [references/skills.md](references/skills.md). Build the outside map, the inside map, and the skill map before any design. Open real pages for the outside map. Open this codebase for the inside map. Search GitHub and download skills into a temporary folder for the skill map. The skill file is that map's method, the same way the survey says how to open a page or a file in this repository.
3. Read [references/diagrams.md](references/diagrams.md). Draw the outside map, the inside map, the skill map, and one composed approach. That drawing order is a reading order, not a rank.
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

The answer is the pictures, in this order. The order is a reading order, not a rank.

1. The outside map. Who already does each part, where those implementations diverge, and which mechanism to borrow.
2. The inside map. A structured list: the part of this codebase, what it does, how to reuse it.
3. The skill map. Which open-source skills you downloaded, what each file says, and which procedure to follow.
4. One composed approach. A diagram of the task built from those three maps, with each borrowed piece citing the page, the path, or the skill it came from.

A name you remember, a file you did not open, a skill you did not download, and a system invented beside one that already does the job do not belong in the pictures.
