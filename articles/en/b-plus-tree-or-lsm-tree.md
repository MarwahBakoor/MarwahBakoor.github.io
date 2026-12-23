---
title: B+ tree or LSM tree?
date: 2026-12-23
topic: Databases
summary: One keeps data tidy as you write. The other writes now and tidies later.
---

Both structures answer the same question: how do you keep data on disk so you can find it again? They differ in when they do the work.

A B+ tree tidies up on every write, so reading is easy. An LSM tree writes quickly and tidies up later, so reading can take more effort.

I made a small game for each, and the examples here come from them.

## B+ tree: a place for everything

A B+ tree is made of pages. The pages at the top only hold signposts: smaller than 40, go left; 70 or more, go right. The data is at the bottom, in the leaves.

To find a key you read one page per level. In the game a page holds 3 keys, so 20 keys need 3 levels. A real page is often 8 or 16 KB and holds hundreds of keys, so even a billion rows need only about 4 levels. The top levels usually stay in memory, which leaves one or two real disk reads.

The leaves are also linked in order. To get everything from 33 to 62, you go down once and then walk sideways. This is why range queries and sorting on an indexed column are fast.

The price is paid on writes. Each key has one correct place, so the database has to change that page. If the page is full, it splits in two, and sometimes its parent splits as well. Random keys, such as UUIDv4, land all over the tree. Keys that grow in order go to the last page.

## LSM tree: write now, sort later

An LSM tree never changes a file after writing it. A write does two things:

- it adds a line to the end of a log, so nothing is lost if the power goes;
- it puts the key in a small sorted table in memory.

When that table is full, it is written to disk in one go as a new sorted file. In the game, 12 writes become just 2 files.

Updates and deletes are also just writes. A new value doesn't replace the old one; it covers it. A delete writes a marker called a tombstone that says "this key is gone".

So the same key can be in several files, and a read has to go from newest to oldest until it finds one. Two things keep that under control:

- **Bloom filters.** Each file has a small filter that answers "definitely not here" or "maybe here". With about 10 bits per key, it says "maybe" wrongly around 1% of the time, so most files that don't have the key are never opened.
- **Compaction.** In the background, files are merged into one. Old values and deleted keys are dropped.

Compaction isn't free. The same data gets written again and again over its life, which is called write amplification.

## Side by side

- **Finding one key:** the B+ tree takes one trip down. The LSM tree may check several files.
- **Ranges:** the B+ tree walks along its leaves. The LSM tree has to merge the range from every file that might hold part of it.
- **Many writes:** the LSM tree writes in order. The B+ tree updates pages all over the disk.
- **Deleting:** the B+ tree removes the key from its page. The LSM tree adds a tombstone and frees the space later.

## Which one?

For most applications, a B+ tree. They read more than they write, and they need ranges and sorting. It is what you get by default in PostgreSQL and in MySQL's InnoDB.

An LSM tree makes sense when writes never stop: events, logs, metrics, messages. RocksDB and Cassandra are built this way.

The real question isn't which one is faster. It's when you would rather pay: a little on every write, or later, in the background and on some reads.
