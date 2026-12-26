# Delivery metrics

**Use numbers without fooling yourself.**

Level 4: Run a department · Leadership · Learn first: [Observability](../tech/observability.md), [Safe releases](../tech/safe-releases.md)

Somebody will ask you if engineering is getting better. "I think so" is not much of an answer. Numbers help, as long as you remember that they describe a system and say very little about a person.

How often do we release? How long does a change take until it is live? How often does it cause trouble, and how long until that is fixed? Watch these over months, for one team at a time. As soon as you give out a target or a bonus for one of them, people will find a way to reach it, and the number will have lost its meaning.

## Where the days go
Twenty changes from an invented team, average time in each step:

| Step | Days |
|---|---|
| Writing the code | 1.5 |
| Waiting for a review | 3.0 |
| Review and corrections | 0.5 |
| Waiting for the release | 4.0 |
| **Total** | **9.0** |

The work takes two days, and the waiting takes seven. If you now ask the developers to hurry up and they become a third faster, you gain half a day. If you release twice a week and not only on Thursdays, you gain much more, and nobody has to work faster.

This is why one number per person is misleading. The time is lost between the people.

## Practise it

Take the last twenty changes of a team and write down when each was started, reviewed and released. You do not need a tool for this. Show it to the team without a comment and ask what they notice. They will find the bottleneck faster than you.

## Using them with care
Marilyn Strathern put Goodhart's law into the form in which it is mostly quoted: when a measure becomes a target, it ceases to be a good measure. If you count releases, there will be more releases, and some of them will be empty.

A few habits help. Look at two numbers that balance each other, such as how often you release and how often that causes trouble. Compare a team only with itself, because an app and an old accounting system live in different worlds. DORA itself lists comparisons between unlike systems as a [common mistake](https://dora.dev/guides/dora-metrics/).

And ask people. "What slowed you down this week?" gives you information that no tool has.

## You have it when

- [ ] A number led to a change in how a team works, and the team suggested it.
- [ ] You refused to rank people by a metric, and could explain why.

## Read more

- [DORA's software delivery metrics](https://dora.dev/guides/dora-metrics/): the best-known delivery metrics, and the traps that come with them.
- [Goodhart's law](https://en.wikipedia.org/wiki/Goodhart%27s_law) (Wikipedia): what happens to a measure once it becomes a target.
- [Cannot Measure Productivity](https://martinfowler.com/bliki/CannotMeasureProductivity.html) (Martin Fowler): why counting output does not work.
- [Value stream mapping for software delivery](https://dora.dev/guides/value-stream-management/) (DORA): how to draw the path from idea to release, with the waiting.
- [Measuring Developer Productivity via Humans](https://martinfowler.com/articles/measuring-developer-productivity-humans.html) (Abi Noda and Tim Cochran): why asking developers is a serious method.
- [An Appropriate Use of Metrics](https://martinfowler.com/articles/useOfMetrics.html) (Patrick Kua): rules for numbers that do not do harm.
- [Measuring an engineering organization](https://lethain.com/measuring-engineering-organizations/) (Will Larson): different numbers for different readers.
- [Maximizing Developer Effectiveness](https://martinfowler.com/articles/developer-effectiveness.html) (Tim Cochran): the small daily delays that add up.

---

[Back to the roadmap](../../README.md)
