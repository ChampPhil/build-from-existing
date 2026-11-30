# Survey

Build three maps before any design. The outside map is other people's implementations. The inside map is this codebase. The skill map is open-source skills downloaded from GitHub. The three maps are equal sources. A claim in any map comes from something opened or downloaded during this run. Coverage on one map does not fill another.

## Split the task first

Write the parts of the task as jobs, not as technologies. "Send a webhook again after a failure" is a part. "Add Redis" is a solution, and it waits until the composed diagram.

Each later row points at one of these parts. Every part gets a row on each map.

## Outside map

Open real pages, real repository files, and real papers. A search hit is a lead. It becomes a source when you open it and can name the mechanism from that page.

For each part, open two implementations when the search finds two. When the search finds one, open that one and record that the search returned one. When the search finds none, write "thin search" and the queries you ran. Leave the row empty of mechanisms.

Record each opened source as:

- Part of the task it covers
- Title
- URL, or the repository path and commit you opened
- The mechanism, in one or two sentences taken from that source
- What to borrow from it for this task

A familiar product name with no opened page is not a source. A summary from memory is not a source. A file path you guessed is not a source. Leave it out.

Prefer, in this order: the project's own documentation or code, a paper or standard that specifies the mechanism, then a write-up that shows the mechanism with enough detail to reuse. Note the kind of source in the record.

## Inside map

Search this repository and open the files. The inside map is a list. One row per part of the task that this codebase already touches, plus a row for a part you searched and did not find.

Each found row has:

- Part of the codebase, as a person would name it
- Path, the file or directory you opened
- What it does, from the code you read
- How to reuse it: the function to call, the file to extend, or the pattern to copy

A path you did not open does not get a row. When a part of the task has no match in this repository, the row says "no inside match" and names the searches you ran. That row is a finding. It is not a reason to add a new subsystem yet. The new-box test decides that, after all three maps exist.

When no repository is open, the inside map is one line: no codebase is open. The composed approach is then built from the outside map and the skill map.

## Skill map

The skill map is open-source skills. A skill is a `SKILL.md` plus the files it tells you to read, taken from a public GitHub repository. It is a source of the same kind as a page you opened or a file in this repository. You read it, you take the mechanism from that text, and you reuse it.

Build this map for every part, including a part the outside map or the inside map already covers.

[skills.md](skills.md) is how you search and how you download a skill into a temporary folder. A search hit is a lead. It becomes a source when the skill folder is in that folder and you have read it.

Record each downloaded skill as:

- Part of the task it covers
- Skill name
- Repository, skill path, and commit
- The mechanism, in one or two sentences taken from the files you read
- What to reuse: the procedure to follow, and the inside path to follow it in when the inside map has one

A skill name you remember, a skills.sh row you did not download, and a `SKILL.md` you saw in search results and did not read are not sources. When the searches return nothing you can use, write "thin search" and the queries you ran. Leave the row empty of procedures. That row is a finding, the same as a thin outside search or an inside miss.

## All three maps stay

Finish the outside map, the inside map, and the skill map before drawing the approach. A mechanism that appears on none of them is a candidate new box, and [new-box.md](new-box.md) is the test it has to pass.
