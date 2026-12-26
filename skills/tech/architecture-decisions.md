# Architecture decisions

**Decide the things that are expensive to undo.**

Level 3: Lead a team · Technology · Learn first: [System design](../tech/system-design.md), [Clear writing](../leadership/clear-writing.md)

Most technical decisions are cheap to reverse, and you should make them quickly. A handful are not: where the data lives, how services talk to each other, who you trust with logins and payments. The skill lies in telling the two kinds apart, and in spending your time on the second.

For those, write down what you are choosing, what else you considered, and what you will have to live with. It helps the people who come later. It helps you as well, since a weak reason looks much weaker once it is written.

## Practise it

Find a decision in your system that people still complain about. Talk to someone who was there and write the record that is missing: what did they know at the time? You will probably end up with more respect for it.

Then do it for your own next decision, before you have made up your mind.

## You have it when

- [ ] People can read why a choice was made without having to ask you.
- [ ] You have changed your mind because of something that came up while you were writing.

## Read more

- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard): the article that made decision records popular.
- [Scaling the Practice of Architecture, Conversationally](https://martinfowler.com/articles/scaling-architecture-conversationally.html) (Andrew Harmel-Law): how teams can decide for themselves and still get good advice.
- [Architectural Decision Records](https://adr.github.io/): background, formats and tools.

---

Next: [Legacy systems](../tech/legacy-systems.md), [Tech strategy](../leadership/tech-strategy.md) · [Back to the roadmap](../../README.md)
