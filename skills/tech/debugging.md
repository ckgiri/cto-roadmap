# Debugging

**Find the cause before you change the code.**

Level 1: Do your own work well · Technology

Debugging is detective work, and the most common way to fail at it is to arrest the first suspect. You see an error, you have a hunch, you change something, and the error goes away. Two weeks later it is back, because you treated the symptom.

The slower way is quicker in the end. Get the bug to happen on demand. Then cut the space in half: is the data already wrong when it arrives, or does it go wrong on the way out? Halve it again. After five or six cuts you are usually looking at the right ten lines.

## Practise it

Take the next bug you get and keep a small log while you work on it. Write down each guess and what you did to test it. When you are done, look at how many guesses were wrong. It is normally most of them, and seeing that on paper makes you a lot more careful about the first one.

If you are stuck, explain the problem out loud from the beginning. It feels silly, and it works remarkably often.

## You have it when

- [ ] You can make a reported bug happen again, or say exactly what is missing to do so.
- [ ] You can tell a colleague why the bug happened, and not only how you made it stop.

## Read more

- [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) (Julia Evans): a few short principles for the moment when nothing makes sense.
- [The Missing Semester](https://missing.csail.mit.edu/) (MIT): has a full lecture on debugging tools.

---

Next: [Testing](../tech/testing.md) · [Back to the roadmap](../../README.md)
