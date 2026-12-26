# Databases

**Know what your queries do, and keep the data safe.**

Level 1: Do your own work well · Technology

The framework hides the database from you, and that is pleasant until a page takes nine seconds. Then you need to know what it was hiding.

Three things cover a lot of ground. An index is a sorted copy that lets the database jump to the right rows, and it only helps if your query fits it. A transaction makes several changes happen together or not at all. And one query per row in a loop will look fine with your ten test records and fall over with ten thousand.

## The query in the loop
A page shows 50 orders with the name of each customer. The code reads the orders, then walks through them and asks for each customer:

```sql
SELECT * FROM orders ORDER BY created_at DESC LIMIT 50;
SELECT * FROM customers WHERE id = 17;
SELECT * FROM customers WHERE id = 23;
-- and 48 more
```

That makes 51 trips to the database. One is enough:

```sql
SELECT o.id, o.total, c.name
FROM orders o
JOIN customers c ON c.id = o.customer_id
ORDER BY o.created_at DESC
LIMIT 50;
```

Now look at the sorting. Without an index on `created_at`, the database has to look at every order to find the newest 50. With one, it can start at the end and stop after 50. Put `EXPLAIN ANALYZE` in front of the query in PostgreSQL, before and after, and compare.

## Practise it

Turn on query logging on your own machine and open the busiest page of your application. Count the queries. Most people are startled the first time. Choose the slowest, look at its plan, and see if you can make it ten times faster without touching the page.

## Before you change a table that is live
A new column on your laptop takes no time. On a table with eighty million rows, the same command may lock out every customer while it runs. So try it on a copy with real sizes and measure it.

Ask yourself what the old version of the application will do with the new table, because both will be there together for some minutes. Adding is mostly harmless. Renaming and deleting are not, and they need several small steps.

And do not trust a backup until you have restored it. Do it once yourself, so that you know how long it takes.

## You have it when

- [ ] You can read a query plan well enough to see where the time goes.
- [ ] You know which of your operations have to be in one transaction, and why.

## Read more

- [Use The Index, Luke](https://use-the-index-luke.com/): a free book on indexes, written for developers.
- [Designing Data-Intensive Applications](https://dataintensive.net/) (Martin Kleppmann, paid book): a deeper look at what databases promise and what they do not.
- [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL documentation): how to read a query plan, line by line.
- [SQL queries don't start with SELECT](https://jvns.ca/blog/2019/10/03/sql-queries-don-t-start-with-select/) (Julia Evans): the order in which a query really happens.
- [SQLBolt](https://sqlbolt.com/) (free exercises): short SQL lessons that you solve in the browser.
- [Don't Do This](https://wiki.postgresql.org/wiki/Don%27t_Do_This) (PostgreSQL wiki): common mistakes, each with a reason.
- [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html) (Pramod Sadalage and Martin Fowler): how to change a database in small steps.

---

Next: [Safe releases](../tech/safe-releases.md), [System design](../tech/system-design.md) · [Back to the roadmap](../../README.md)
