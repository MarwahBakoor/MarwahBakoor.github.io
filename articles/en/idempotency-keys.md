---
title: Idempotency keys, explained
date: 2026-10-03
topic: Backend
summary: How to make a Pay button safe to press twice.
---

A user taps Pay, the network stalls, and they tap again. Did we charge them once or twice? Idempotency keys make the answer “once”, every time.

## The idea

The client creates a unique key for each action it intends and sends it with the request. The server remembers the key and the result. If the same key arrives again, it returns the stored result instead of doing the work again.

```
POST /payments
Idempotency-Key: 6f1c2a90-3d7e-4b8a-9a41-2c5e8f0d7b13
```

## Where it goes wrong

Two requests with the same key can arrive at the same moment. Store the key with a unique constraint before doing the work, so the second request waits or fails fast instead of racing the first.

Keys also need an expiry. A day is usually enough for retries, and it keeps the table small.

## Rule of thumb

Any endpoint that moves money, sends a message, or creates something a person will see twice deserves a key.
