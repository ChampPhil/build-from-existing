# Failing answers

The same task as [pass.md](pass.md): when an order webhook fails, send it again, and stop after repeated failure. The answers below are rejected.

## A map from memory

```mermaid
flowchart LR
  stripe[Stripe-style retries]
  outbox[A typical transactional outbox]
  bus[Publish to a bus]
  stripe --> outbox --> bus
```

Rejected. No page was opened. "Stripe-style" and "a typical transactional outbox" are names from memory. The inside of the repository was never searched. No skill was downloaded. There is no composed approach with paths or skill commits.

A passing outside node names the page, as in [pass.md](pass.md): Receive Stripe events in your webhook endpoint, https://docs.stripe.com/webhooks. A passing skill node names the repository, the path, and the commit.

## A second system beside the code that already delivers

Inside map, correctly started:

| Part of the codebase | Path | What it does | How to reuse it |
| --- | --- | --- | --- |
| Deliver the webhook | orders/deliver.py | Posts the payload and writes one attempt row | Extend this function |

Composed diagram:

```mermaid
flowchart TD
  svc[WebhookService]
  orch[RetryOrchestrator]
  q[new retry queue]
  svc --> orch --> q
```

Rejected. `orders/deliver.py` is on the inside map and missing from the approach. `WebhookService`, `RetryOrchestrator`, and the new queue repeat the job that file already does. None of them is marked `NEW`, and none of them says which job `orders/deliver.py` or `jobs/queue.py` cannot do. The skill map is missing, so the stop those boxes invent was never checked against a downloaded skill.

The passing shape extends `orders/deliver.py` and calls `jobs/queue.py`. The schedule and the stop are the downloaded skill's, cited with its path and commit, as in [pass.md](pass.md).

## Two maps, and no skill map

Outside map and inside map, filled in as in [pass.md](pass.md). No skill search. The composed diagram caps retries at 8 because that number sounds familiar.

Rejected. The skill map is a third map, equal to the other two. A finished outside map does not fill it. A number from memory is not a downloaded skill. The passing stop cites `skills/webhook-platform-design/SKILL.md` at commit `c042e5dc688e541c5078206dba695157d63961fa`.

## A skill named and not downloaded

Skill map:

| Part | Skill | Repo, path, commit | What it says to do | Follow or leave |
| --- | --- | --- | --- | --- |
| Try again | webhook-platform-design |  | Use its retry policy | Follow |

Rejected. The skills.sh row was not downloaded, and no file was read. That is the same failure as a page that was not opened. The passing row has the repository, the path, the commit, and a mechanism taken from the file.

## A procedure written beside a skill that already has one

The skill map matches [pass.md](pass.md). The composed diagram then retries three times, immediately, in a new loop, and drops the event.

Rejected. The downloaded skill already specifies exponential backoff and a dead-letter when the budget is exhausted. The new loop repeats that job. It is a parallel system, the same failure as a second queue beside `orders/deliver.py`.
