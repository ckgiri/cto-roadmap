# Testing

**Write tests that let you change code without fear.**

Level 1: Do your own work well · Technology · Learn first: [Debugging](../tech/debugging.md)

A test is worth having if it fails when something is really broken, and stays quiet when it is not. Plenty of tests do neither. They check that the code does what the code does, and they break each time somebody renames a method.

Think about behaviour. A customer with an expired coupon pays the full price. That sentence is still true after you have rewritten everything behind it, so it makes a good test. Many fast, small tests and a few slow ones that go through the whole system is a sensible mix for most teams.

## Practise it

For your next bug, write the test first. Watch it fail, then fix the code. Now you know two things: the bug is gone, and the test can see it.

After that, take a piece of code that you would not dare to change on a Friday afternoon, and add tests until you would.

## You have it when

- [ ] You delete or rewrite code and trust the tests to tell you if something broke.
- [ ] When a test fails, you can usually see from its name what is wrong.

## Read more

- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (Ham Vocke): which kinds of tests to write and how many of each, with examples.

---

Next: [Code review](../tech/code-review.md), [Safe releases](../tech/safe-releases.md), [Legacy systems](../tech/legacy-systems.md) · [Back to the roadmap](../../README.md)
