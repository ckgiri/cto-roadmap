# Reading code

**Find your way in a system you did not write.**

Level 1: Do your own work well · Technology

Courses teach you to write code. At work you mostly read it, and a codebase of some size cannot be read from top to bottom like a book. You have to learn to move around in it.

Start from something you can see. Pick a button or an address, search for its text, and follow the calls inwards. Skip what you do not need, and accept that some parts stay dark for now. The history helps as well: `git log` and `git blame` can tell you when a strange line appeared, and the commit next to it often tells you why.

## Following one request
Say you have to change the text on an invoice and you have never seen the project. Search for a phrase from the invoice itself, such as "Payable within". You land in a template. Search for the name of the template, and you find the class that fills it. See who calls that class, and you are at the job that runs each night.

You have now read perhaps four files out of two thousand, and you know the path from the clock to the paper. Draw it on a sheet with four boxes. The next time you need something in this area, you begin with that sheet and add a fifth box.

## Practise it

Once a week, open a file that you have never touched and give it twenty minutes. Try to say in three sentences what it is for, what comes in and what goes out. Then ask the person who knows it best whether you got it right.

Tests are a good way in, too. They show how the author meant the thing to be used.

## Questions to ask of a file
- Who calls this, and what would they notice if it were gone?
- Which part has changed most often? `git log --oneline -- path/to/file` will tell you.
- What does it assume about its input without checking?
- Is there a test that shows the normal case?

Do not try to judge the code while you are reading it for the first time. It is hard to understand something and be annoyed by it at the same moment. Make a note of what bothers you, and look at the note again when you know why the code is like that. Half of the points will usually be gone.

## You have it when

- [ ] You can find the place to change for a small request without asking for directions.
- [ ] Before you remove a line that looks pointless, you find out why it is there.

## Read more

- [Chesterton's Fence](https://fs.blog/chestertons-fence/): the classic argument for understanding something before you take it away.
- [Pro Git](https://git-scm.com/book/en/v2): see the chapters on searching and on debugging with Git.
- [Contributing to Complex Projects](https://mitchellh.com/writing/contributing-to-complex-projects) (Mitchell Hashimoto): a step-by-step way into a large codebase that you do not know.
- [The Architecture of Open Source Applications](https://aosabook.org/en/) (free online): authors explain how their well-known programs are built.
- [Viewing and understanding files](https://docs.github.com/en/repositories/working-with-files/using-files/viewing-and-understanding-files) (GitHub Docs): how to see the history and the last change of each line in the browser.

---

Next: [Code review](../tech/code-review.md) · [Back to the roadmap](../../README.md)
