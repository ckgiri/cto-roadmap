# Safe releases

**Put changes live in small steps you can undo.**

Level 2: Make others better · Technology · Learn first: [Testing](../tech/testing.md), [Databases](../tech/databases.md)

Big releases are frightening because there is so much in them. If something breaks, it could be any of forty changes. Teams react by releasing less often, and then the next release is even bigger.

Go the other way. Release one small thing, watch it, release the next. For this you need to be able to do two things: go back quickly, and separate putting code live from switching it on. Database changes need special care, as old and new code will be running side by side for a while.

## Practise it

Before your next release, write down how you would undo it, and then really do it once on the test system. If going back needs a person with special knowledge, that is the first thing to repair.

Later, try a feature flag for something harmless. Remember to remove it afterwards. Old flags are a kind of clutter that bites.

## You have it when

- [ ] You release on an ordinary afternoon and go home at the usual time.
- [ ] You have rolled back a release, and it took minutes.

## Read more

- [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html): the different kinds of feature flags and what they cost you.
- [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html) (Danilo Sato): how to change something that others depend on, step by step.

---

Next: [Observability](../tech/observability.md), [System design](../tech/system-design.md), [Delivery metrics](../leadership/delivery-metrics.md) · [Back to the roadmap](../../README.md)
