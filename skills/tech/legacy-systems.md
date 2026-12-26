# Legacy systems

**Replace old systems while they keep running.**

Level 4: Run a department · Technology · Learn first: [Architecture decisions](../tech/architecture-decisions.md), [Testing](../tech/testing.md)

Legacy usually means a system that earns money and that people are afraid of. The first fact deserves some respect.

Starting again from nothing is tempting, and it tends to take far longer than anybody said. Meanwhile the old system still needs care, so you are paying for both. It is safer to replace one piece at a time, let the old and new run next to each other, compare the results, and switch over. Then comes the part that many teams never reach, which is to turn the old piece off.

## Two real cases
When GitHub rewrote the code that decides who may see which repository, tests alone were not enough for them. They ran the old and the new code side by side on real requests, always gave the user the old answer, and recorded each difference. The [tool they built for it](https://blog.github.com/developer-skills/application-development/scientist/) is called Scientist.

Stripe had to move hundreds of millions of subscriptions to a new table while customers were being charged. [They did it](https://stripe.com/blog/online-migrations) in four phases: write to both places, move the reading, move the writing, and remove the old data. Each phase could be checked before the next one began.

Neither company needed a weekend with the system switched off.

## Practise it

Choose the smallest piece of your oldest system that could live on its own. Put tests around what it does today, including the odd things. Replace only that, and measure how long it really took. Now you can make an estimate for the rest that is based on something.

## Before you promise a date
Find out who still uses the old system. Switch on logging for a full month, since some things only run on the last day. You will meet a report that is opened once a year by somebody in accounting, and it is better to meet it now.

Collect the odd rules as well. If the old code adds a fee for customers from one single town, someone once had a reason. Ask before you leave it out.

And plan the end from the start. Agree on a date after which nobody may add anything to the old system. Without that, it will keep growing on one side while you are taking it apart on the other.

## You have it when

- [ ] You have switched off an old system, and it is still off.
- [ ] You can say what the old system costs per month, in time and in money.

## Read more

- [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) (Martin Fowler): the pattern of growing a new system around the old one.
- [Migrations](https://lethain.com/migrations/) (Will Larson): why the finish is the part that counts.
- [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) (Joel Spolsky): a famous warning against starting from zero, from the year 2000.
- [Scientist: Measure Twice, Cut Once](https://blog.github.com/developer-skills/application-development/scientist/) (GitHub): compare old and new code on real traffic.
- [Online migrations at scale](https://stripe.com/blog/online-migrations) (Stripe): the four phases in detail, with code.
- [Patterns of Legacy Displacement](https://martinfowler.com/articles/patterns-legacy-displacement/) (Ian Cartwright, Rob Horn and James Lewis): ways to replace a system piece by piece.
- [Understand Legacy Code](https://understandlegacycode.com/) (Nicolas Carlo): practical advice on changing code without tests.
- [Deconstructing the Monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) (Shopify): a company that cleaned up its large application and kept it whole.

---

[Back to the roadmap](../../README.md)
