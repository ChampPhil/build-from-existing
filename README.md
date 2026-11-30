# Build from existing

A skill for coding agents. It teaches the agent to design a task from three equal sources of work that already exists, and to show that design as diagrams. The sources are other people's implementations, this codebase, and open-source skills downloaded from GitHub.

## Install

From a terminal:

```bash
npx skills add ChampPhil/build-from-existing
```

That copies the skill onto the machine and links it into the agents already installed there, including Cursor, Claude Code, and Codex. The source repo is [ChampPhil/build-from-existing](https://github.com/ChampPhil/build-from-existing).

To see the skill without installing it:

```bash
npx skills add ChampPhil/build-from-existing --list
```

## The problems this aims to solve

Ask a coding agent how to build something and it does one of three things. Each spends the run on a design that was never checked against work that already exists.

It answers from memory. The diagram names libraries, files, and "how Stripe does it" that nobody opened. The boxes look specific. They were guessed.

```mermaid
flowchart TD
  ask["Task: how should we build this"]
  ask --> memory["Answer from memory"]
  memory --> boxes["Boxes named like real systems"]
  boxes --> closed["No page, repo, or paper was opened"]
  closed --> guess["The approach is a guess"]
```

Or it does open real work, agrees to reuse it, and then designs a second system beside it. The survey sits in the answer as decoration. The design is new.

```mermaid
flowchart TD
  ask["Task: how should we build this"]
  ask --> opened["Opens what other people shipped"]
  opened --> agrees["Agrees to reuse it"]
  agrees --> second["Designs a new service, queue, or module beside it"]
  second --> decor["The survey is decoration"]
  decor --> wasted["The run is spent on a system the task already had"]
```

Or it fills the outside map and the inside map, then writes the procedure itself. A public skill that already contains those steps was never downloaded. The two maps look complete. The third source was skipped, so the procedure is still a guess.

```mermaid
flowchart TD
  ask["Task: how should we build this"]
  ask --> two["Opens pages and reads the repo"]
  two --> skips["Does not download a skill"]
  skips --> writes["Writes the procedure from scratch"]
  writes --> guess["The third source was skipped"]
```

People describe the second one constantly. The agent is told to reuse the pieces that already exist. It says okay. Then it invents new infrastructure. A vague line that says "do not overengineer" does not catch this. The agent has to show the existing piece, from any of the three sources, before it is allowed to add a new one.

```mermaid
flowchart LR
  told["Told: reuse what already exists"]
  told --> says["Says: okay"]
  says --> invents["Invents a parallel system"]
  invents --> bill["The run goes to work nobody asked for"]
```

## What the skill does

In simple terms, this skill teaches coding agents to build from existing. Existing means three equal sources: implementations other people have shipped, the patterns already in this codebase, and open-source skills downloaded from GitHub for this run. None of the three is a supplement. A part covered by one source is still surveyed on the other two.

```mermaid
flowchart LR
  people["Other people's implementations"]
  code["This codebase"]
  skills["Open-source skills"]
  people --> approach["One approach for this task"]
  code --> approach
  skills --> approach
```

The skill drills this pattern in.

**1. The agent is given a task.**

```mermaid
flowchart LR
  person["A person asks for a design or a build"] --> task["The task"]
```

**2. The agent opens real pages, real repos, and real papers.**

A search hit is a lead. It counts when the agent opens it.

```mermaid
flowchart LR
  task["The task"] --> pages["Pages"]
  task --> repos["Repositories"]
  task --> papers["Papers"]
```

**3. The agent builds a map of existing implementations in the external world.**

For each part of the task, the map says how other people solved that part, where those solutions diverge, and what to borrow.

```mermaid
flowchart TD
  task["Task parts X, Y, Z"]
  task --> x["X: who solved it, and the mechanism"]
  task --> y["Y: who solved it, and the mechanism"]
  task --> z["Z: who solved it, and the mechanism"]
  x --> borrow["What to borrow"]
  y --> borrow
  z --> borrow
```

**4. The agent looks inward, into the codebase.**

It writes a structured list. Each row is a part of the codebase, what it does, and how to reuse it.

```mermaid
flowchart LR
  repo["This repository"] --> list["Part / what it does / how to reuse it"]
```

| Part of the codebase | What it does | How to reuse it |
| --- | --- | --- |
| The file or system that already touches this job | What the opened code actually does | Call it, or extend it |

**5. The agent downloads open-source skills from GitHub.**

This map is equal to the other two. The agent searches for every part, downloads each skill it will use into a temporary folder, and reads `SKILL.md`. A search hit counts when the files are in that folder.

```mermaid
flowchart LR
  task["The task"] --> find["Search public skills"]
  find --> temp["Temp folder outside the repo"]
  temp --> read["Read SKILL.md and the files it points to"]
```

For each part, the map says which skill was downloaded, the repository, path, and commit, and the procedure to follow. A thin search is written down the same way a thin outside search is written down.

| Part | Skill | How to reuse it |
| --- | --- | --- |
| The job a public skill already specifies | The `SKILL.md` downloaded from GitHub | Follow that file |

**6. The agent composes the three maps into a diagram-heavy task approach.**

The last picture is one flow. A box in it comes from the outside map, with the page it came from, from the inside list, with the path it came from, or from the skill map, with the repository, path, and commit. A box may cite more than one map when more than one map has the piece.

```mermaid
flowchart TD
  outside["Outside map: how other people solved X, Y, Z"]
  inside["Inside list: part, what it does, how to reuse it"]
  skills["Skill map: the procedure in the downloaded skill"]
  outside --> one["One diagram of the approach"]
  inside --> one
  skills --> one
  one --> cited["Each box cites a page, a path, or a skill"]
```

A box that comes from none of the three maps is marked new. It sits next to the existing piece that was checked, and the label says the one job that piece cannot do. A new module, service, or schema without that mark is not part of the answer.

```mermaid
flowchart TD
  box["A box in the final diagram"]
  box --> fromOutside["Cites a page that was opened"]
  box --> fromInside["Cites a path that was opened"]
  box --> fromSkill["Cites a skill that was downloaded"]
  box --> marked["Marked new, beside the piece that cannot do the job"]
```

The agent stops when that diagram is done. Building starts when the person asks for it.

## The files

```text
build-from-existing/
├── SKILL.md
├── README.md
├── references/
│   ├── survey.md
│   ├── skills.md
│   ├── diagrams.md
│   └── new-box.md
└── examples/
    ├── pass.md
    └── fail.md
```

`SKILL.md` is the procedure the agent loads. `references/survey.md` is the three maps and what counts as a source on each. `references/skills.md` is how the skill map is searched and downloaded. `references/diagrams.md` is what each picture must show. `references/new-box.md` is the test a new box has to pass. `examples/pass.md` is one finished answer. `examples/fail.md` is a diagram from memory, a second system beside code that already does the job, and a skill map that was skipped or named without a download.
