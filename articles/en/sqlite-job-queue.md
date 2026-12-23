---
title: Using SQLite as a job queue
date: 2026-12-23
topic: Backend
summary: One SQL statement stops two workers taking the same job. Restarts and retries need a little more.
---

My ticket triage service takes in a support ticket and asks a model to sort it. The model can take seconds, or fail, so that work can't happen inside the request. It has to go on a queue.

The usual answer is Redis or RabbitMQ. I was already storing the tickets in SQLite, so I used that as the queue too.

## The queue is a table

Every ticket gets one row in a jobs table:

```
CREATE TABLE classification_jobs (
    ticket_id TEXT PRIMARY KEY,
    status TEXT NOT NULL,      -- pending, processing, classified, failed
    attempts INTEGER NOT NULL DEFAULT 0,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL
)
```

The ticket and its job are saved in the same transaction. That is the best part of keeping both in one database: a ticket can't be saved without its job, and a job can't exist without its ticket. With a separate queue, a crash between the two writes can lose one of them.

## Two workers, one ticket

Four workers look for pending jobs. The obvious way to take one has two steps: find a pending job, then mark it as processing.

The bug is in the gap between them. Worker A finds ticket 7. Before A marks it, worker B looks and finds ticket 7 too. Now both are classifying it, and with a paid model you pay twice.

The fix is to have no gap. Finding and claiming become one statement:

```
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

SQLite lets only one connection write at a time. So while one worker runs this, the others wait. When their turn comes, ticket 7 is no longer pending and they get the next one. `RETURNING` hands back the id, so there is no second query to get wrong.

## What happens after a restart

If the process stops halfway, some jobs are left marked as processing, and nobody is working on them.

When the service starts, and before any worker runs, it moves every processing job back to pending. That is safe because there is only one process: if it is just starting, nothing else can be working on those jobs. The runs that were cut off are recorded as failed, so the history stays honest.

## Retries

A job gets three attempts, with a wait of one second and then two. Each attempt is its own row in a runs table, with the reason it failed. When a ticket ends up as failed, I can see what happened each time and not only the last time.

## Where it stops working

- **More than one machine.** SQLite is a file on one disk. The restart trick also assumes a single process.
- **A lot of writes.** One writer at a time is fine for support tickets. It isn't for thousands of jobs a second.
- **Instant pickup.** Idle workers check once a second, so a new ticket can wait that long.
- **A job that crashes the process.** An interrupted attempt isn't counted, so a job that always brings the service down would be tried again after every restart. Counting the attempt when it starts would fix that.

If I needed more than one machine, I'd move to Postgres and keep the same design. It has `FOR UPDATE SKIP LOCKED`, which lets workers skip jobs that others are taking, without waiting.

For one service on one machine, a table and one careful statement were enough. The code is [on GitHub](https://github.com/MarwahBakoor/ticket-triage-service).
