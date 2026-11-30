# Build from existing

A skill for coding agents. It designs a task from work that already exists, and shows that design as diagrams.

The agent looks in three places: implementations other people have shipped, the parts of this codebase that already do the job, and open-source skills downloaded from GitHub for this run. The answer cites the page, the path, or the skill each piece came from.

## Install

```bash
npx skills add ChampPhil/build-from-existing
```

That installs the skill for the agents already on the machine, including Cursor, Claude Code, and Codex. Source: [ChampPhil/build-from-existing](https://github.com/ChampPhil/build-from-existing).

To list the skills without installing them:

```bash
npx skills add ChampPhil/build-from-existing --list
```

## Files

- `SKILL.md` is the procedure the agent loads.
- `references/survey.md` is the outside map and the inside map.
- `references/skills.md` is how a skill is found and downloaded.
- `references/diagrams.md` is what each picture shows.
- `references/new-box.md` is when a new piece is allowed.
- `examples/pass.md` is one finished answer. `examples/fail.md` is the answers that are rejected.
