---
title: Reading a flame graph
date: 2026-08-21
topic: Tools
summary: Width is time, height is depth, and colour means nothing.
---

Flame graphs look intimidating until you know three rules.

## Width is time

Each box is a function. The wider it is, the more samples landed in it, so the more time it took. Look for wide boxes first.

## Height is depth

A box sits on top of the function that called it. Tall towers mean deep call stacks, which is not a problem by itself.

## Colour means nothing

In most tools, colours are random or grouped by package. Don’t read meaning into red.

```
node --prof app.js
node --prof-process isolate-*.log > profile.txt
```

The habit that helps most: find the widest box near the top of a tower. That is where your program spends time doing its own work, not waiting on someone else’s.
