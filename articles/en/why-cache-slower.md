---
title: Why our cache made things slower
date: 2026-11-12
topic: Backend
summary: We added Redis in front of an API to cut latency. p95 went up instead.
---

We put Redis in front of the orders API expecting a clear win. The hit rate climbed past 90% within a day. Then the dashboards showed p95 latency up by about 40%.

## What we measured first

Redis itself was fast: lookups came back in under a millisecond. The network hop was fine too. So the time had to be going somewhere inside our own process.

A profile of one slow request showed it. Most of the time sat in `JSON.parse`. We were caching the whole order object, line items and history included, and parsing around 200 KB on every hit.

```
const hit = await cache.get('order:' + id)
if (hit) return JSON.parse(hit) // ~18 ms for large orders
```

## Why the database was faster

The database query only selected the columns the page needed. The cache stored everything, because storing everything felt safe. A hit was cheaper to fetch and far more expensive to use.

## The fix

We stopped caching the full object and cached the response for each screen instead: small, flat, and already shaped for the client.

```
await cache.set('order-summary:' + id, JSON.stringify({
  id, status, total, itemCount
}), { EX: 300 })
```

p95 dropped below where it was before the cache existed. The payload per hit went from about 200 KB to under 1 KB.

## What I took from it

A cache moves cost around; it doesn’t remove it. Measure the whole path, including the work you do after the hit, and cache the thing you actually send, not the thing you happen to have.
