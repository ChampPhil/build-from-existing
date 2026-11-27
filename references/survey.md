# Survey

Build two maps before any design. The outside map is other people's implementations. The inside map is this codebase. A claim in either map comes from something opened during this run.

## Split the task first

Write the parts of the task as jobs, not as technologies. "Send a webhook again after a failure" is a part. "Add Redis" is a solution, and it waits until the composed diagram.

Each later row points at one of these parts.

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

A path you did not open does not get a row. When a part of the task has no match in this repository, the row says "no inside match" and names the searches you ran. That row is a finding. It is not a reason to add a new subsystem yet. The new-box test decides that, after both maps exist.

When no repository is open, the inside map is one line: no codebase is open. The composed approach is then built from the outside map alone.

## Both maps stay

Finish the outside map and the inside map before drawing the approach. A mechanism that appears in neither map is a candidate new box, and [new-box.md](new-box.md) is the test it has to pass.
