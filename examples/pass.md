# Passing answer

This is the shape of a finished answer. The repository is fictional. The two external pages are real, and the skill was read from GitHub. The mechanisms below are taken from those sources. Copy the shape. Do not copy this task into an unrelated problem.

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

## Skill map

`npx skills find webhook`, plus queries for retrying a failed delivery and for dead-lettering one. Several leads came back, including Clerk, Zoom, and Paddle skills. Those are a vendor's own console, a different job, so they were not downloaded. One skill covers this task. It was downloaded to a temp folder and read.

`webhook-platform-design`, repository `samber/developer-platform-skills`, path `skills/webhook-platform-design/SKILL.md`, commit `c042e5dc688e541c5078206dba695157d63961fa`.

Section 4 of that file says: promise at-least-once delivery, use exponential backoff spanning roughly a day, treat `2xx` as the ack that stops retries, expect that ack within about 10 seconds, and dead-letter the event when the retry budget is exhausted. The file names the Svix shape as 8 attempts over about 27.5 hours. The same file says it is for the provider side. This product is the sender, so the skill covers the task.

```mermaid
flowchart LR
  subgraph skill [webhook-platform-design]
    ack[2xx within about 10 seconds stops retries]
    backoff[Exponential backoff across about a day]
    dead[Dead-letter when the budget is exhausted]
    ack --> backoff --> dead
  end
```

| Part | Skill | Repo, path, commit | What it says to do | Follow or leave |
| --- | --- | --- | --- | --- |
| Deliver | webhook-platform-design | samber/developer-platform-skills, skills/webhook-platform-design/SKILL.md, c042e5dc688e541c5078206dba695157d63961fa | 2xx within about 10 seconds stops retries | Follow, in orders/deliver.py. Stripe's page describes the same ack. |
| Try again | webhook-platform-design | samber/developer-platform-skills, skills/webhook-platform-design/SKILL.md, c042e5dc688e541c5078206dba695157d63961fa | Exponential backoff across about a day. The file names 8 attempts over about 27.5 hours. | Follow, by calling jobs/queue.py. GitHub's page says the sender owns the redelivery. |
| Stop | webhook-platform-design | samber/developer-platform-skills, skills/webhook-platform-design/SKILL.md, c042e5dc688e541c5078206dba695157d63961fa | Dead-letter when the retry budget is exhausted | Follow, by extending jobs/queue.py. The inside map has no stop. |

## Composed approach

No new box. The stop is on the skill map, and the place to store it is on the inside map.

```mermaid
flowchart TD
  post["orders/deliver.py writes the attempt, then returns success"]
  later["jobs/queue.py runs the next attempt on the skill's backoff"]
  stop["Dead-letter when the skill's retry budget is exhausted"]
  post --> later --> stop
  stop --> post
```

`orders/deliver.py` keeps the post and the attempt row, and returns success once that row is written. The early return is Stripe, https://docs.stripe.com/webhooks. The ack window is the skill's "within about 10 seconds," `skills/webhook-platform-design/SKILL.md` at commit `c042e5dc688e541c5078206dba695157d63961fa`.

The next try is `jobs/queue.py`. GitHub's docs say the sender owns redelivery, https://docs.github.com/en/webhooks/using-webhooks/handling-failed-webhook-deliveries. The delay is the skill's exponential schedule from that same file: about a day, the shape it names as 8 attempts over about 27.5 hours.

The stop is that file's dead-letter when the retry budget is exhausted, stored by extending `jobs/queue.py`. The enqueue function stores a run time and a callable and has no max-attempt field. The rule comes from the skill. The file is where it is written.
