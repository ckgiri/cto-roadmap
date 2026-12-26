# Code review

**Catch what matters and leave the rest.**

Level 2: Make others better · Technology · Learn first: [Reading code](../tech/reading-code.md), [Testing](../tech/testing.md)

A review has two jobs. It should stop dangerous mistakes from going live, and it should spread knowledge about the code. Arguing about brackets does neither, so let a formatter take care of that.

Read the description first and ask yourself how you would have done it. Then look for what is not there: the missing case, the missing test, the error that is swallowed. Comments about missing things are worth more than comments about the things in front of you.

## The same comment, three ways
Somebody has written a function that sends a request without a time limit. You could say:

- "This is wrong." The author now has to guess what you mean, and feels stupid while doing so.
- "Please add a timeout." This is clear, and the author will add it without knowing why.
- "If the payment service hangs, this request will wait for ever and take one of our workers with it. Could we give up after five seconds and show the error page?"

The third one takes you thirty seconds longer. It explains the danger, it offers a way out, and the author will think of it the next time without you.

## Practise it

For two weeks, sort your comments before you send them. Which ones would you fight for? Say so in those, and mark all the others as optional. You may find that you had been fighting about everything.

And if a change is good, say what is good about it. It takes one line.

## Make it easy to review your own work
Reviews are slow mostly because the changes are large. Google's guide for authors calls 100 lines a reasonable size and says that 1000 is usually too much. Split the tidying up from the change in behaviour, since the reader has to look at them in different ways.

Read your own change first, in the same view that the reviewer will see. You will find a forgotten debug line more often than you would like. Write two sentences on why the change is needed and one on how you tested it.

As a reviewer, remember that you are not looking for perfect code. The same guide says to approve a change once it clearly makes the codebase better, even if you would have done it differently.

## You have it when

- [ ] Your reviews come back within a day, and people ask for you.
- [ ] You have found a real problem in someone's change, and they thanked you for it.

## Read more

- [Google's code review guide](https://google.github.io/eng-practices/review/): what a review should look at, in a clear order.
- [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html) (Google): how to write comments that people can accept.
- [Conventional Comments](https://conventionalcomments.org/): labels that show how serious a comment is.
- [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) (Google): when a change is good enough to approve.
- [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html) (Google): why small changes are reviewed faster and how to split large ones.
- [How to Do Code Reviews Like a Human](https://mtlynch.io/human-code-reviews-1/) (Michael Lynch): how to criticise code without starting a fight.
- [How to Make Your Code Reviewer Fall in Love with You](https://mtlynch.io/code-review-love/) (Michael Lynch): the same subject from the author's side.

---

[Back to the roadmap](../../README.md)
