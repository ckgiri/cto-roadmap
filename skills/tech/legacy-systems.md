# Legacy systems

**Replace old systems while they keep running.**

Level 4: Run a department · Technology · Learn first: [Architecture decisions](../tech/architecture-decisions.md), [Testing](../tech/testing.md)

Legacy usually means a system that earns money and that people are afraid of. The first fact deserves some respect.

Starting again from nothing is tempting, and it tends to take far longer than anybody said. Meanwhile the old system still needs care, so you are paying for both. It is safer to replace one piece at a time, let the old and new run next to each other, compare the results, and switch over. Then comes the part that many teams never reach, which is to turn the old piece off.

## Practise it

Choose the smallest piece of your oldest system that could live on its own. Put tests around what it does today, including the odd things. Replace only that, and measure how long it really took. Now you can make an estimate for the rest that is based on something.

## You have it when

- [ ] You have switched off an old system, and it is still off.
- [ ] You can say what the old system costs per month, in time and in money.

## Read more

- [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) (Martin Fowler): the pattern of growing a new system around the old one.
- [Migrations](https://lethain.com/migrations/) (Will Larson): why the finish is the part that counts.
- [Things You Should Never Do, Part I](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) (Joel Spolsky): a famous warning against starting from zero, from the year 2000.

---

[Back to the roadmap](../../README.md)
