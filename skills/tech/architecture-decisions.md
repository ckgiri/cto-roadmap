# Architecture decisions

**Decide the things that are expensive to undo.**

Level 3: Lead a team · Technology · Learn first: [System design](../tech/system-design.md), [Clear writing](../leadership/clear-writing.md)

Most technical decisions are cheap to reverse, and you should make them quickly. A handful are not: where the data lives, how services talk to each other, who you trust with logins and payments. The skill lies in telling the two kinds apart, and in spending your time on the second.

For those, write down what you are choosing, what else you considered, and what you will have to live with. It helps the people who come later. It helps you as well, since a weak reason looks much weaker once it is written.

## What a record can look like
This one is invented, and it is long enough:

> **12. Keep search inside PostgreSQL** (accepted, 3 March)
>
> We have 60,000 products, and customers complain that search does not forgive typing errors. We looked at a separate search server and at the text search that PostgreSQL already has.
>
> We will use PostgreSQL. We already run it, and in our test it found the right product for 46 of the 50 most common searches.
>
> We accept that ranking will be simpler, and that we cannot easily offer suggestions while people type. If we pass half a million products, or if suggestions become important, we will look at this again.

The last paragraph is the valuable one. Whoever reads this in two years will know whether the reasons still hold.

## Practise it

Find a decision in your system that people still complain about. Talk to someone who was there and write the record that is missing: what did they know at the time? You will probably end up with more respect for it.

Then do it for your own next decision, before you have made up your mind.

## One-way and two-way doors
In his [letter to shareholders for 2016](https://www.aboutamazon.com/news/company-news/2016-letter-to-shareholders), Jeff Bezos wrote that many decisions are doors that open both ways. You can go through, look around and come back, so you do not need a heavy process for them. He also thought that about 70 percent of the information you would like to have should be enough for most decisions.

To find out which kind of door you are at, ask what it would cost to undo this in a year. A library for formatting dates: one afternoon. The way customers are identified in every system: perhaps never. It is also worth asking whether you can turn the second kind into the first, for example by trying it with one customer or by keeping the old data for a while.

## You have it when

- [ ] People can read why a choice was made without having to ask you.
- [ ] You have changed your mind because of something that came up while you were writing.

## Read more

- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard): the article that made decision records popular.
- [Scaling the Practice of Architecture, Conversationally](https://martinfowler.com/articles/scaling-architecture-conversationally.html) (Andrew Harmel-Law): how teams can decide for themselves and still get good advice.
- [Architectural Decision Records](https://adr.github.io/): background, formats and tools.
- [Architecture decision record](https://github.com/architecture-decision-record/architecture-decision-record) (examples and templates): many real formats to choose from.
- [MADR](https://adr.github.io/madr/) (template): a slightly longer format with room for the options.
- [The C4 model](https://c4model.com/) (Simon Brown): four levels of drawings, so that a diagram has one clear subject.
- [Software Architecture Guide](https://martinfowler.com/architecture/) (Martin Fowler): what architecture is, and why it matters.
- [Technology Radar](https://www.thoughtworks.com/radar) (Thoughtworks): one consultancy's view of which tools to try and which to avoid.

---

Next: [Legacy systems](../tech/legacy-systems.md), [Tech strategy](../leadership/tech-strategy.md) · [Back to the roadmap](../../README.md)
