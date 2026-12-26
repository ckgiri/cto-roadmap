# Databases

**Know what your queries do, and keep the data safe.**

Level 1: Do your own work well · Technology

The framework hides the database from you, and that is pleasant until a page takes nine seconds. Then you need to know what it was hiding.

Three things cover a lot of ground. An index is a sorted copy that lets the database jump to the right rows, and it only helps if your query fits it. A transaction makes several changes happen together or not at all. And one query per row in a loop will look fine with your ten test records and fall over with ten thousand.

## Practise it

Turn on query logging on your own machine and open the busiest page of your application. Count the queries. Most people are startled the first time. Choose the slowest, look at its plan, and see if you can make it ten times faster without touching the page.

## You have it when

- [ ] You can read a query plan well enough to see where the time goes.
- [ ] You know which of your operations have to be in one transaction, and why.

## Read more

- [Use The Index, Luke](https://use-the-index-luke.com/): a free book on indexes, written for developers.
- [Designing Data-Intensive Applications](https://dataintensive.net/) (Martin Kleppmann, paid book): a deeper look at what databases promise and what they do not.

---

Next: [Safe releases](../tech/safe-releases.md), [System design](../tech/system-design.md) · [Back to the roadmap](../../README.md)
