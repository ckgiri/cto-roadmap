# Build vs buy

**Decide what to own and what to rent.**

Level 4: Run a department · Business · Learn first: [Business case](../business/business-case.md), [System design](../tech/system-design.md)

Developers underestimate what it costs to own something, and overestimate how special their needs are. Both mistakes push in the same direction, so if you are unsure, you are probably leaning too far towards building.

Ask what customers choose you for. Build that. For the rest, compare the cost over several years, with your own hours in it, and think about how you would get out again. And look at old decisions from time to time. What was right for a team of five can be wrong for fifty.

## The sum for a made-up case
Your team wants to write its own tool for customer appointments. "Two months for two people" sounds cheap next to a product that costs 500 euros a month.

| Over three years | Build | Buy |
|---|---|---|
| Start | 4 person-months, 32,000 | Setup, 5,000 |
| Running | 3 days a month, 43,200 | 18,000 |
| **Total** | **75,200** | **23,000** |

This is with 8,000 euros for a person-month and 400 for a day. The line that most people forget is the second one. Software wants updates, somebody has to answer questions, and after a year there are wishes.

The table does not decide for you. If appointments are the reason why customers come to you, 52,000 euros more may be money well spent.

## Practise it

List the internal tools that your team has built. For each one, estimate the hours that went into it last year, and look up what a ready-made product would cost. At least one line will make you think.

Before you buy, test the export. It tells you more about a vendor than the demo does.

## Leaving again
Before you sign, find out what leaving would look like. Can you get all of your data out, in a format that another program can read? How long would you need? What would your customers notice?

Do not overdo it. You can also spend a fortune on staying independent, by building a layer in front of everything so that it could be exchanged one day. Gregor Hohpe has a good [article on this](https://martinfowler.com/articles/oss-lockin.html): being tied to something has a cost, and so does avoiding it.

When 37signals [decided to leave the cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0), one argument was that their growth was predictable. For a company that may triple next year, the same sum could come out the other way. Copy the way they calculated. The result belongs to them.

## You have it when

- [ ] You bought something that your team would have loved to build, and it was right.
- [ ] You know how you would leave your three most important vendors.

## Read more

- [Why we're leaving the cloud](https://world.hey.com/dhh/why-we-re-leaving-the-cloud-654b47e0) (37signals): a company that made the decision a second time, with its numbers.
- [In Defense of Not-Invented-Here Syndrome](https://www.joelonsoftware.com/2001/10/14/in-defense-of-not-invented-here-syndrome/) (Joel Spolsky): when building it yourself is the right answer.
- [Learn Wardley Mapping](https://learnwardleymapping.com/): a way of drawing what is special and what has become ordinary.
- [Don't get locked up into avoiding lock-in](https://martinfowler.com/articles/oss-lockin.html) (Gregor Hohpe): what it costs to stay independent.
- [Utility Vs Strategic Dichotomy](https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html) (Martin Fowler): why the two kinds of software need different treatment.
- [Total cost of ownership](https://en.wikipedia.org/wiki/Total_cost_of_ownership) (Wikipedia): what belongs in the sum besides the price.
- [Choosing technology: an introduction](https://www.gov.uk/service-manual/technology/choosing-technology-an-introduction) (GOV.UK Service Manual): short questions to ask before you choose.
- [The Best Code is No Code At All](https://blog.codinghorror.com/the-best-code-is-no-code-at-all/) (Jeff Atwood): a reminder for people who like to build.

---

Next: [Vendors and contracts](../business/vendors-and-contracts.md) · [Back to the roadmap](../../README.md)
