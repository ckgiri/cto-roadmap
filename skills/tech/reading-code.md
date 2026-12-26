# Reading code

**Find your way in a system you did not write.**

Level 1: Do your own work well · Technology

Courses teach you to write code. At work you mostly read it, and a codebase of some size cannot be read from top to bottom like a book. You have to learn to move around in it.

Start from something you can see. Pick a button or an address, search for its text, and follow the calls inwards. Skip what you do not need, and accept that some parts stay dark for now. The history helps as well: `git log` and `git blame` can tell you when a strange line appeared, and the commit next to it often tells you why.

## Practise it

Once a week, open a file that you have never touched and give it twenty minutes. Try to say in three sentences what it is for, what comes in and what goes out. Then ask the person who knows it best whether you got it right.

Tests are a good way in, too. They show how the author meant the thing to be used.

## You have it when

- [ ] You can find the place to change for a small request without asking for directions.
- [ ] Before you remove a line that looks pointless, you find out why it is there.

## Read more

- [Chesterton's Fence](https://fs.blog/chestertons-fence/): the classic argument for understanding something before you take it away.
- [Pro Git](https://git-scm.com/book/en/v2): see the chapters on searching and on debugging with Git.

---

Next: [Code review](../tech/code-review.md) · [Back to the roadmap](../../README.md)
