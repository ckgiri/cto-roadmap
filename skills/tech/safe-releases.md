# Safe releases

**Put changes live in small steps you can undo.**

Level 2: Make others better · Technology · Learn first: [Testing](../tech/testing.md), [Databases](../tech/databases.md)

Big releases are frightening because there is so much in them. If something breaks, it could be any of forty changes. Teams react by releasing less often, and then the next release is even bigger.

Go the other way. Release one small thing, watch it, release the next. For this you need to be able to do two things: go back quickly, and separate putting code live from switching it on. Database changes need special care, as old and new code will be running side by side for a while.

## A real case: how Slack goes live
Slack has [described its deploys](https://slack.engineering/deploys-at-slack/). A new build goes first to servers that Slack's own staff use. Then it gets about 2 percent of the real traffic. If the charts stay calm, it is widened to 10, 25, 50, 75 and at last 100 percent. If something breaks, they go back to the previous build first and look for the cause afterwards.

You probably do not need seven steps. But you can take over the idea with very little: release to your own colleagues in the morning and to the customers after lunch, and decide beforehand which chart has to stay calm.

## Practise it

Before your next release, write down how you would undo it, and then really do it once on the test system. If going back needs a person with special knowledge, that is the first thing to repair.

Later, try a feature flag for something harmless. Remember to remove it afterwards. Old flags are a kind of clutter that bites.

## Renaming a column without an outage
Suppose that `name` should become `full_name`. In one step, this breaks every server that still runs the old code. In five, it breaks nothing:

1. Add `full_name` and leave `name` alone.
2. Release code that writes both and reads the old one.
3. Copy the old values across, in small portions.
4. Release code that reads the new one.
5. Stop writing `name`, wait a week or two, and remove it.

You can go back after each of the first four. It looks like a lot of trouble for one column, and it is still less than an evening of repairing data.

## You have it when

- [ ] You release on an ordinary afternoon and go home at the usual time.
- [ ] You have rolled back a release, and it took minutes.

## Read more

- [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html): the different kinds of feature flags and what they cost you.
- [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html) (Danilo Sato): how to change something that others depend on, step by step.
- [Deploys at Slack](https://slack.engineering/deploys-at-slack/) (Slack Engineering): a release process in steps, with the reasons behind it.
- [Canary Release](https://martinfowler.com/bliki/CanaryRelease.html) (Danilo Sato): try a new version on a few users first.
- [Working in small batches](https://dora.dev/capabilities/working-in-small-batches/) (DORA): why small pieces are safer, and how to cut them.
- [Trunk Based Development](https://trunkbaseddevelopment.com/) (Paul Hammant): how teams avoid long-lived branches.
- [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html) (Martin Fowler): the practices that make frequent releases possible.

---

Next: [Observability](../tech/observability.md), [System design](../tech/system-design.md), [Delivery metrics](../leadership/delivery-metrics.md) · [Back to the roadmap](../../README.md)
