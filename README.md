# Build from existing

A skill for coding agents. When you ask how to build something, the agent designs it from work that already exists, and shows that design as diagrams.

## Install

```bash
npx skills add ChampPhil/build-from-existing
```

That installs the skill for the agents already on the machine, including Cursor, Claude Code, and Codex. Source: [ChampPhil/build-from-existing](https://github.com/ChampPhil/build-from-existing).

## The problem

Ask a coding agent how to build something and it usually does one of two things.

It answers from memory. The diagram names libraries, files, and "how Stripe does it" that nobody opened. The boxes look specific. They were guessed.

Or it does open real work, agrees to reuse it, and then designs a second system beside it. A new service, a new queue, a new module. The survey sits in the answer as decoration.

It also writes the procedure itself when a public skill already says how to do the job.

```mermaid
flowchart TD
  ask["How should we build this"]
  ask --> memory["Answer from memory"]
  ask --> beside["Design a new system beside one that exists"]
  ask --> rewrite["Write a procedure a skill already contains"]
  memory --> guess["The design was never checked"]
  beside --> guess
  rewrite --> guess
```

## What the agent does

The skill makes the agent do three things before it draws the approach.

```mermaid
flowchart LR
  others["How other people solved it"]
  code["What this codebase already does"]
  skills["Skills downloaded from GitHub"]
  others --> approach["One diagram of the approach"]
  code --> approach
  skills --> approach
```

**Look at how other people already solved each part.** It opens real pages, repositories, and papers. For each part of the task it records the mechanism and what to borrow. A name it remembers does not count.

**Look at this codebase.** It finds the files that already do those jobs and says how to call or extend them. A path it did not open does not count.

**Download open-source skills from GitHub.** It searches for skills that already specify the work, downloads them into a temporary folder, and reads them. A skill it did not download does not count. When it builds the thing, it follows those skills.

The answer is a diagram of the approach built from those three. Each piece cites the page, the path, or the skill it came from. A new piece has to name the existing piece that was checked, the one job that piece cannot do, and where that limit was read. The agent stops at the diagram unless you asked it to build.
