# Diagrams

The answer is the diagrams. Prose is a label, a citation, or a one-line finding such as "thin search" or "no inside match." Draw these three, in this order, after both maps exist.

Use Mermaid flowcharts and tables. They travel in chat, in markdown, and in a pull request. When the environment has a richer diagram surface, use it for the same three pictures and the same labels.

## 1. Outside map

One flowchart per opened implementation, covering the parts of the task that implementation actually does. Each node is a step a person could point at in the source. The node label names who does the step.

Then one comparison across those implementations, part by part:

- The part of the task
- What each opened source does for that part
- Where they diverge
- Borrow or leave, and the mechanism you are borrowing

A source with no URL or opened path does not appear. A part with a thin search appears as a row that says the search was thin.

## 2. Inside map

A table, one row per part:

| Part of the codebase | Path | What it does | How to reuse it |
| --- | --- | --- | --- |

A "no inside match" row keeps the part of the task in the first column, leaves the path empty, and says no match in the last column along with the search you ran. When no repository is open, the table is the single line from the survey.

Add a flowchart beside the table when several inside parts call each other. The nodes are the paths you opened.

## 3. Composed approach

One flowchart of the approach for this task. This is the last picture, and it is the approach.

Every node is one of these:

- An outside mechanism. The label cites the title and URL from the outside map.
- An inside part. The label cites the path from the inside map, and the reuse note says whether you are calling it or extending it.
- A new box. The label starts with `NEW`. It sits beside the existing piece you checked. [new-box.md](new-box.md) is the test.

Under the flowchart, a short breakdown lists the nodes in order and repeats the citation on each one. The breakdown and the flowchart describe the same approach.

Extending a path already on the inside map stays on that inside node. The label says what is added. It is not a second system drawn next to the old one.
