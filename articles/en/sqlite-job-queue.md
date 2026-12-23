---
title: Using SQLite as a job queue
date: 2026-12-23
topic: Backend
summary: How I used the database itself as a job queue, without Redis.
---

A job queue is used when you have work that takes time and you don't want the user to wait for it. In my [Ticket Triage](https://github.com/MarwahBakoor/ticket-triage-service) project, every ticket needs a model to classify it. The model can be slow or fail, so the classification happens in the background.

Redis or RabbitMQ is usually used for this, but the tickets were already stored in SQLite, so I used it as the queue too.

## The idea

Each ticket has a row in a jobs table with its status: `pending`, `processing`, `classified` or `failed`. The ticket and its job are saved in the same transaction, so one is never saved without the other.

## The problem: two workers take the same ticket

I have 4 workers looking for jobs. If each worker finds a job and then changes its status, two of them can find the same ticket before the status changes, and it gets classified twice.

The solution is to find the job and claim it in one statement:

```sql
UPDATE classification_jobs
SET status = 'processing', updated_at = ?
WHERE ticket_id = (
    SELECT ticket_id FROM classification_jobs
    WHERE status = 'pending'
    ORDER BY updated_at, ticket_id
    LIMIT 1
)
RETURNING ticket_id
```

SQLite allows one write at a time, so the second worker waits, and when its turn comes it takes the next ticket.

## If the service stops

Jobs that were `processing` go back to `pending` as soon as the service starts again. If the classification fails, each ticket gets 3 attempts, and the reason for each failure is saved.

## When should you use it?

It is a good fit if you have one service on one machine and not too many jobs. If you have more than one machine or a lot of writes, it is better to use something else.

Bonus: Postgres has `FOR UPDATE SKIP LOCKED`, which does the same idea without the workers waiting for each other.
