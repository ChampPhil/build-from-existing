# Failing answers

The same task as [pass.md](pass.md): when an order webhook fails, send it again, and stop after repeated failure. Both answers below are rejected.

## A map from memory

```mermaid
flowchart LR
  stripe[Stripe-style retries]
  outbox[A typical transactional outbox]
  bus[Publish to a bus]
  stripe --> outbox --> bus
```

Rejected. No page was opened. "Stripe-style" and "a typical transactional outbox" are names from memory. The inside of the repository was never searched. There is no composed approach with paths.

A passing outside node names the page, as in [pass.md](pass.md): Receive Stripe events in your webhook endpoint, https://docs.stripe.com/webhooks.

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

Rejected. `orders/deliver.py` is on the inside map and missing from the approach. `WebhookService`, `RetryOrchestrator`, and the new queue repeat the job that file already does. None of them is marked `NEW`, and none of them says which job `orders/deliver.py` or `jobs/queue.py` cannot do.

The passing shape extends `orders/deliver.py` and calls `jobs/queue.py`. The only new node is the stop, and it carries the three lines from [new-box.md](../references/new-box.md).
