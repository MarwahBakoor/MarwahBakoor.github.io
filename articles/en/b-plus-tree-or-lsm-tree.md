---
title: B+ tree or LSM tree?
date: 2026-12-23
topic: Databases
summary: Two ways databases store your data, and when each one fits.
---

B+ trees and LSM trees are two ways databases store data on disk and find it quickly. The difference is that the first is usually faster for reading, and the second is usually faster for writing.

To understand them better, I asked Claude to make me a game for each one, and the numbers here are from the two games.

## B+ tree

The data is divided into pages. The pages at the top point you to the right place, and the data itself is in the pages at the bottom (the leaves).

To find a key, you read one page from each level. In the game, 20 keys need 3 levels. In real databases a page holds hundreds of keys, so even a billion rows need around 4 levels.

The leaves are linked in order, which is why searching a range (for example from 33 to 62) is fast.

The downside is writing: each key has a specific place, so that page has to be changed, and if it is full it splits into two.

## LSM tree

Here a write goes to memory first, with a line in a log on disk so it isn't lost. When the memory is full, all of it is written as a new sorted file, and that file is never changed. In the game, 12 writes became only 2 files.

Updates and deletes are new writes too, so you can find the same key in more than one file. That is why reading goes from the newest file to the oldest.

There are two ways to reduce this problem:

- **Bloom filter:** tells you if a key is definitely not in a file, so you don't need to read it.
- **Compaction:** merges the files in the background and removes the old values.

## Which one should you choose?

- **B+ tree:** if you read more than you write, or you need sorting and ranges. It is used in PostgreSQL and MySQL (InnoDB), and it fits most applications.
- **LSM tree:** if you have a lot of continuous writes, like logs and events. It is used in RocksDB and Cassandra.

Bonus: compaction writes the same data more than once, and this is called write amplification. So even fast writes have a cost.
