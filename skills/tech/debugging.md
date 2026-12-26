# Debugging

**Find the cause before you change the code.**

Level 1: Do your own work well · Technology

Debugging is detective work, and the most common way to fail at it is to arrest the first suspect. You see an error, you have a hunch, you change something, and the error goes away. Two weeks later it is back, because you treated the symptom.

The slower way is quicker in the end. Get the bug to happen on demand. Then cut the space in half: is the data already wrong when it arrives, or does it go wrong on the way out? Halve it again. After five or six cuts you are usually looking at the right ten lines.

## A made-up example
A shop sends some order confirmations twice. The first suspect is the mail provider, because it had trouble last month. Before anyone opens a ticket there, a developer looks at ten doubled messages and sees that all of them belong to orders above 500 euros.

That one fact removes the mail provider from the list, since it knows nothing about amounts. Next question: does our own log show one send or two? Two. So the fault is on our side, before the message leaves. What happens only to large orders? A fraud check, which saves the order again when it is done, and saving an order is what triggers the mail. It took four questions, and nobody had changed a line of code until the answer was there.

## Practise it

Take the next bug you get and keep a small log while you work on it. Write down each guess and what you did to test it. When you are done, look at how many guesses were wrong. It is normally most of them, and seeing that on paper makes you a lot more careful about the first one.

If you are stuck, explain the problem out loud from the beginning. It feels silly, and it works remarkably often.

## When you are stuck
Write down what you know for certain, and be strict about it. "The config is correct" often means that you looked at it on Monday. Check it again on the machine where the fault happens.

Then change one thing at a time and put it back if it made no difference. If the bug was not there last month, let `git bisect` search the history for you. With a thousand commits in between, it needs about ten steps.

And take a break after an hour without progress. A surprising number of bugs are found on the way to the coffee machine.

## You have it when

- [ ] You can make a reported bug happen again, or say exactly what is missing to do so.
- [ ] You can tell a colleague why the bug happened, and not only how you made it stop.

## Read more

- [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) (Julia Evans): a few short principles for the moment when nothing makes sense.
- [The Missing Semester](https://missing.csail.mit.edu/) (MIT): has a full lecture on debugging tools.
- [Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) (Google SRE book): a method for finding faults in large systems, with the usual traps.
- [git bisect](https://git-scm.com/docs/git-bisect) (Git documentation): let Git find the commit that introduced a bug.
- [What does debugging a program look like?](https://jvns.ca/blog/2019/06/23/a-few-debugging-resources/) (Julia Evans): how the work feels from the inside, with further reading.
- [Rubber duck debugging](https://en.wikipedia.org/wiki/Rubber_duck_debugging) (Wikipedia): where the habit of explaining your bug to an object comes from.

---

Next: [Testing](../tech/testing.md) · [Back to the roadmap](../../README.md)
