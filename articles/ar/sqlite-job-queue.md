---
title: استخدام SQLite كـ job queue
date: 2026-12-23
topic: Backend
summary: كيف استخدمت قاعدة البيانات نفسها كطابور للمهام بدون Redis.
---

الـjob queue أو طابور المهام يُستخدم لما يكون عندك شغل ياخذ وقت وما تبي المستخدم ينتظره. في مشروع [Ticket Triage](https://github.com/MarwahBakoor/ticket-triage-service) كل تذكرة تحتاج نموذج يصنّفها، والنموذج ممكن يتأخر أو يفشل، فالتصنيف يصير في الخلفية.

غالبًا يُستخدم Redis أو RabbitMQ لهذا الشي، لكن التذاكر محفوظة أصلًا في SQLite، فاستخدمتها كطابور بعد.

## الفكرة

كل تذكرة لها صف في جدول المهام، وفيه حالتها: `pending` أو `processing` أو `classified` أو `failed`. التذكرة والمهمة ينحفظون في نفس الـtransaction، فما تنحفظ وحدة بدون الثانية.

## المشكلة: اثنين workers ياخذون نفس التذكرة

عندي 4 workers يدورون على المهام. لو كل worker يبحث عن مهمة وبعدها يغيّر حالتها، ممكن اثنين يلقون نفس التذكرة قبل ما تتغير الحالة، وتتصنف مرتين.

الحل أن البحث والحجز يكونون في جملة وحدة:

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

الـSQLite تسمح بعملية كتابة وحدة في نفس الوقت، فالـworker الثاني ينتظر، ولما يجي دوره ياخذ التذكرة اللي بعدها.

## لو توقفت الخدمة

المهام اللي كانت `processing` ترجع `pending` أول ما تشتغل الخدمة من جديد. ولو فشل التصنيف، كل تذكرة لها 3 محاولات، وسبب كل فشل ينحفظ.

## متى تستخدمها؟

مناسبة لو عندك خدمة وحدة على جهاز واحد وعدد المهام مو كبير. لو عندك أكثر من جهاز أو كتابة كثيرة، الأفضل تستخدم شي ثاني.

نقطة إضافية: Postgres فيها `FOR UPDATE SKIP LOCKED`، وتسوي نفس الفكرة بدون ما ينتظر الـworkers بعض.
