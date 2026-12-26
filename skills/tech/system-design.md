# System design

**Choose a design you can explain and afford.**

Level 2: Make others better · Technology · Learn first: [Databases](../tech/databases.md), [Safe releases](../tech/safe-releases.md)

System design is often practised as drawing boxes for a company with a hundred million users. At work it is mostly about something else: the few hundred or few thousand users that you have, the team you have, and what will be hard to change later.

So begin with rough numbers. How many requests, how much data, how quickly does it grow? You will often find that one server and one database are enough for years. Then ask about each part of your drawing: what happens to the others when this one is down?

## Practise it

Take a system you know well and design it again on one page, with a limit: only half as many boxes. What would you lose? Sometimes it is something important, and sometimes you cannot think of anything.

Compare two designs by asking which one you would rather repair at night.

## You have it when

- [ ] You can explain your design to a new colleague in ten minutes.
- [ ] You have left something out on purpose, and you know when you would add it.

## Read more

- [System Design Primer](https://github.com/donnemartin/system-design-primer): the building blocks, with drawings and exercises.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) (Dan McKinley): why each new technology has a price that you pay for years.
- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) (Martin Fowler): the case for starting with one application.

---

Next: [Architecture decisions](../tech/architecture-decisions.md), [Build vs buy](../business/build-vs-buy.md) · [Back to the roadmap](../../README.md)
