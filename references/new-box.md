# The new-box test

A new box is a module, service, schema, queue, abstraction, or step in the composed diagram that is not on the outside map and not on the inside map.

Most tasks do not need one. Extending a file you opened is reuse. Calling a function you opened is reuse. Borrowing a mechanism from a page you opened, and implementing that mechanism inside a file you opened, is reuse. Those stay on the borrowed node.

## The three lines

A new box stays only when the diagram shows all three, next to the box:

1. The existing piece you checked. An outside URL, or an inside path.
2. The one job that piece cannot do.
3. Where you read that limit. The same URL or path, and what on that page or in that file says the limit.

Remove the box when any line is missing. Fold the job back into the existing piece.

A new box whose existing piece is "none" is allowed only when the outside row for that part is a thin search and the inside row is no match. The three lines then say that, and they name the queries. Inventing a platform for a part you did not search fails the test.

## Parallel systems

A second service, a second queue, or a second module that repeats a job an inside path or an opened implementation already does is a parallel system. It fails the test. The composed diagram keeps the existing piece and extends it.

The box also fails when its "job it cannot do" is a preference for a new shape, a new name, or a cleaner design. The job has to be something the existing piece does not do, read from the source.
