# Testing

**Write tests that let you change code without fear.**

Level 1: Do your own work well · Technology · Learn first: [Debugging](../tech/debugging.md)

A test is worth having if it fails when something is really broken, and stays quiet when it is not. Plenty of tests do neither. They check that the code does what the code does, and they break each time somebody renames a method.

Think about behaviour. A customer with an expired coupon pays the full price. That sentence is still true after you have rewritten everything behind it, so it makes a good test. Many fast, small tests and a few slow ones that go through the whole system is a sensible mix for most teams.

## Two tests for the same thing
Here is a test for the expired coupon that will break as soon as somebody tidies up:

```text
calls CouponRepository.find() once
calls isExpired() once
does not call applyDiscount()
```

And here is one that will survive:

```text
given a coupon that ended yesterday
when a customer pays for a 40 euro order with it
then the customer pays 40 euros
and sees the message "This coupon has expired"
```

The first describes the inside of the code. If you merge two methods, it goes red although nothing is broken, and after a few of those, people stop taking red seriously. The second describes what was promised to the customer.

## Practise it

For your next bug, write the test first. Watch it fail, then fix the code. Now you know two things: the bug is gone, and the test can see it.

After that, take a piece of code that you would not dare to change on a Friday afternoon, and add tests until you would.

## Tests that fail now and then
A test that fails once in twenty runs does more harm than a missing one, because it teaches the team to press "run again". When a real fault turns up, they press "run again" too.

Take such a test out of the main run on the day you notice it, and give somebody the task of repairing or deleting it within a week. The usual reasons are few: it depends on the clock, on the order in which tests run, on data left behind by another test, or on a fixed waiting time.

Coverage is worth a look as well, as long as you use it to find code without any tests. As a target it tells you very little, since a line can be executed without anything being checked.

## You have it when

- [ ] You delete or rewrite code and trust the tests to tell you if something broke.
- [ ] When a test fails, you can usually see from its name what is wrong.

## Read more

- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (Ham Vocke): which kinds of tests to write and how many of each, with examples.
- [Eradicating Non-Determinism in Tests](https://martinfowler.com/articles/nonDeterminism.html) (Martin Fowler): why unreliable tests are dangerous and how to repair them.
- [Test Coverage](https://martinfowler.com/bliki/TestCoverage.html) (Martin Fowler): what the percentage can tell you and what it cannot.
- [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html) (Google Testing Blog): the case for small tests, told with an example.
- [Testing Overview](https://abseil.io/resources/swe-book/html/ch11.html) (Software Engineering at Google): a long chapter on how a very large company tests.

---

Next: [Code review](../tech/code-review.md), [Safe releases](../tech/safe-releases.md), [Legacy systems](../tech/legacy-systems.md) · [Back to the roadmap](../../README.md)
