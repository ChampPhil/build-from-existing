# Passing answer

This is the shape of a finished answer. The repository is fictional. The two external pages are real, and the mechanisms below are taken from them. Copy the shape. Do not copy this task into an unrelated problem.

**Task.** When an order webhook fails, send it again, and stop after repeated failure.

**Parts.** Deliver the webhook. Decide when to try again. Stop after repeated failure.

## Outside map

Stripe retries a live-mode event for up to three days with exponential backoff, and the endpoint has to return `2xx` quickly or the delivery counts as failed. A retried delivery gets a new signature. Handling the event has to tolerate being called more than once.

Source: Receive Stripe events in your webhook endpoint, https://docs.stripe.com/webhooks

GitHub does not retry failed webhook deliveries on its own. The documented fix is a scheduled script that lists deliveries, finds the ones whose status is not `OK`, and asks GitHub to redeliver those.

Source: Handling failed webhook deliveries, https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries

```mermaid
flowchart LR
  subgraph stripe [Stripe]
    post1[Endpoint returns 2xx fast]
    retry1[Stripe retries for up to 3 days]
    post1 --> retry1
  end
  subgraph github [GitHub]
    fail[Delivery status is not OK]
    job[Scheduled script lists failures]
    again[Script asks GitHub to redeliver]
    fail --> job --> again
  end
```

| Part | Stripe | GitHub | Borrow |
| --- | --- | --- | --- |
| Deliver | Your endpoint returns 2xx before slow work | Your server must answer within 10 seconds | Return success before slow work. Stripe, https://docs.stripe.com/webhooks |
| Try again | Stripe retries with exponential backoff | You run a scheduled script that redelivers | A delayed job you own, because this product is the sender. GitHub, https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries |
| Stop | Stripe stops around three days | The script decides which failures to redeliver | Cap the attempts in the job you own |

## Inside map

| Part of the codebase | Path | What it does | How to reuse it |
| --- | --- | --- | --- |
| Deliver the webhook | orders/deliver.py | Posts the payload and writes one attempt row | Extend this function. Keep the post and the attempt row. |
| Run later | jobs/queue.py | Runs a function after a delay | Call it with the next attempt time. It has no stop condition. |
| Stop after repeated failure |  | No inside match. Searched `retry`, `dead letter`, `attempt`. |  |

## Composed approach

```mermaid
flowchart TD
  post["orders/deliver.py posts and writes the attempt"]
  later["jobs/queue.py runs the next attempt after a delay"]
  stop["NEW stop after 8 attempts"]
  post --> later --> stop
  stop --> post
```

`orders/deliver.py` gains an early return of success to the caller once the attempt row is written, borrowed from Stripe, https://docs.stripe.com/webhooks. The next try is `jobs/queue.py` with a growing delay, borrowed from the scheduled redelivery in GitHub's docs, https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries, and from Stripe's backoff.

`NEW` stop after 8 attempts. Existing piece: `jobs/queue.py`, which runs a delayed function and has no max-attempt field. The job it cannot do: refuse another run of the same delivery. Limit read in `jobs/queue.py`, in the enqueue function, which stores a run time and a callable.
