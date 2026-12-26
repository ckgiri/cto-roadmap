# Tech strategy

**Say where technology is going, on one page.**

Level 5: Lead with the business · Leadership · Learn first: [Architecture decisions](../tech/architecture-decisions.md), [Setting priorities](../business/priorities.md)

A strategy is there to help people decide when you are not in the room. If it says that you want to be modern, secure and fast, it does not help anyone, because every option can claim to be that.

Say what your real problem is, what you will do about it, and what you will leave alone. The last part is the most useful and the least popular. You do not have to invent it all, either. Look at the good decisions that your teams have made in the last year, and write down what they have in common.

<!-- [CK STORY: a strategy or a direction you set, what you left out, and how people reacted] -->

## What one page can say
An invented strategy for a company with 25 developers:

> **Problem.** We run four shops for four countries, each with its own code. Every legal change is built four times, and it is late in at least one of them.
>
> **What we will do.** We bring everything into one shop, one country at a time, starting with the smallest. New features are only built there. One team of five owns it and does nothing else.
>
> **What we will not do.** We will not rewrite the warehouse software. We will not start an app this year. The old shops get legal changes and security updates, and nothing more.
>
> **How we will notice that it is working.** By December two countries have moved, and a legal change is built once for both.

A developer who is asked for a new feature in an old shop can say no, and can point to this page. That is what it is for.

## Practise it

Write it on one page and give it to a developer who has not seen it before. Then ask about a real choice that is coming up: "According to this page, what should we do?" If the answer is "it depends", the page needs another round.

## Signs that something is off
If nobody disagrees with it, it probably says nothing. Turn each sentence round and see whether a sensible company could choose the opposite. "We value quality" fails this test. "We build new features only in the new shop" passes.

If it has twelve points, it is a list of wishes. If it does not mention what it costs or who does it, it is a hope.

And if it was written alone and then announced, it will be ignored in a polite way. Show a draft to the people who will have to live with it, and take their objections seriously. The page may only change a little. The people will have read it, though.

## You have it when

- [ ] Teams decide things according to your strategy without asking you.
- [ ] You can name something you turned down because of it.

## Read more

- [Good engineering strategy is boring](https://lethain.com/good-engineering-strategy-is-boring/) (Will Larson): how to build a strategy out of decisions you already have.
- [Crafting Engineering Strategy](https://craftingengstrategy.com/) (Will Larson): the same subject at book length, with real cases.
- [Engineering strategy](https://staffeng.com/guides/engineering-strategy/) (StaffEng): write five design documents, then see what they share.
- [Writing strategies and visions](https://lethain.com/strategies-visions/) (Will Larson): the difference between the two, and how to write each.
- [Managing technical quality in a codebase](https://lethain.com/managing-technical-quality/) (Will Larson): what to try first, before you begin a large programme.
- [Learn Wardley Mapping](https://learnwardleymapping.com/) (Ben Mosior): draw where you stand before you decide where to go.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) (Dan McKinley): a strategy that fits into three words.

---

[Back to the roadmap](../../README.md)
