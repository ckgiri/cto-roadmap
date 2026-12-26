# System design

**Choose a design you can explain and afford.**

Level 2: Make others better · Technology · Learn first: [Databases](../tech/databases.md), [Safe releases](../tech/safe-releases.md)

System design is often practised as drawing boxes for a company with a hundred million users. At work it is mostly about something else: the few hundred or few thousand users that you have, the team you have, and what will be hard to change later.

So begin with rough numbers. How many requests, how much data, how quickly does it grow? You will often find that one server and one database are enough for years. Then ask about each part of your drawing: what happens to the others when this one is down?

## Rough numbers for a made-up case
Someone wants a system for booking meeting rooms, for a group with 20,000 employees. It sounds big. Let us count.

If each person makes two bookings a week, that is 40,000 a week, or 8,000 on a working day. Spread over eight hours, it comes to 1,000 an hour, which is one every three or four seconds. Suppose Monday at nine is twenty times busier. That is still only five or six per second. If a booking takes one kilobyte, a year of them fits into about two gigabytes.

So one ordinary database will do, and you can spend your thoughts on the real difficulty, which is what happens when two people want the same room at the same moment.

## Practise it

Take a system you know well and design it again on one page, with a limit: only half as many boxes. What would you lose? Sometimes it is something important, and sometimes you cannot think of anything.

Compare two designs by asking which one you would rather repair at night.

## Questions to put to any design
- What happens when this box is down for ten minutes? And when it is only slow?
- Where is the one true copy of this data?
- Can the same message arrive twice, and does that do any harm?
- What will cost the most if we have ten times as many users?
- Who will be able to repair it when the author is on holiday?

Slow is often worse than down. If a service is gone, the call fails at once. If it is slow, everybody who is waiting for it becomes slow as well, until nothing moves. That is why each call to another system needs a time limit, and a decision on what to do when the time is up.

## You have it when

- [ ] You can explain your design to a new colleague in ten minutes.
- [ ] You have left something out on purpose, and you know when you would add it.

## Read more

- [System Design Primer](https://github.com/donnemartin/system-design-primer): the building blocks, with drawings and exercises.
- [Choose Boring Technology](https://mcfunley.com/choose-boring-technology) (Dan McKinley): why each new technology has a price that you pay for years.
- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) (Martin Fowler): the case for starting with one application.
- [Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (Amazon Builders' Library): how to deal with slow and failing neighbours.
- [Cloud Design Patterns](https://learn.microsoft.com/en-us/azure/architecture/patterns/) (Microsoft): a catalogue of known problems and solutions.
- [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) (Rich Hickey, video): the difference between something simple and something familiar.
- [Goodbye Microservices](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices) (Twilio Segment): a team that went back to one service, and why.
- [Awesome Scalability](https://github.com/binhnguyennus/awesome-scalability) (reading list): how large companies solved growth, sorted by topic.

---

Next: [Architecture decisions](../tech/architecture-decisions.md), [Build vs buy](../business/build-vs-buy.md) · [Back to the roadmap](../../README.md)
