# CTO Roadmap

**40 skills on the way from developer to CTO, one page each.**

Read a page in about five minutes, practise the skill at work for a few weeks, and tick it off when you have a real example. Every page explains the skill, shows it in an example, gives you something to try in the job you already have, and tells you how you can see that you have it. At the end there are links for reading on.

Some examples are real, and those link to the source. The others are invented, and they say so.

## Where to start

| You are... | Start with |
|---|---|
| A developer | [Level 1](#level-1-do-your-own-work-well) |
| A senior developer | [Level 2](#level-2-make-others-better) |
| A tech lead, or about to become one | [Level 3](#level-3-lead-a-team) |
| An architect, a manager or a head of engineering | [Level 4](#level-4-run-a-department) |
| A CTO | [Level 5](#level-5-lead-with-the-business) |

Then look through the level below yours. Most people find a gap there, and it is usually the most useful place to begin.

## The map

```mermaid
flowchart TD
    subgraph L1["Level 1: Do your own work well"]
        direction LR
        tech1["<b>Technology</b><br/>Debugging<br/>Reading code<br/>Testing<br/>Databases<br/>Security basics"]
        people1["<b>People</b><br/>Asking for help"]
        business1["<b>Business</b><br/>Knowing the customer"]
        leadership1["<b>Leadership</b><br/>Clear writing"]
    end
    subgraph L2["Level 2: Make others better"]
        direction LR
        tech2["<b>Technology</b><br/>Code review<br/>Safe releases<br/>Observability<br/>System design"]
        people2["<b>People</b><br/>Giving feedback<br/>Pairing and mentoring"]
        business2["<b>Business</b><br/>Estimating"]
        leadership2["<b>Leadership</b><br/>Managing your time"]
    end
    subgraph L3["Level 3: Lead a team"]
        direction LR
        tech3["<b>Technology</b><br/>Incident response<br/>Architecture decisions"]
        people3["<b>People</b><br/>Delegation<br/>One-to-ones<br/>Hard conversations<br/>Hiring"]
        business3["<b>Business</b><br/>Saying no<br/>Business case"]
        leadership3["<b>Leadership</b><br/>Running meetings"]
    end
    subgraph L4["Level 4: Run a department"]
        direction LR
        tech4["<b>Technology</b><br/>Legacy systems"]
        people4["<b>People</b><br/>Conflict<br/>Team design"]
        business4["<b>Business</b><br/>Reading a budget<br/>Build vs buy<br/>Vendors and contracts"]
        leadership4["<b>Leadership</b><br/>Presenting to leaders<br/>Delivery metrics<br/>Leading change"]
    end
    subgraph L5["Level 5: Lead with the business"]
        direction LR
        people5["<b>People</b><br/>Growing leaders"]
        business5["<b>Business</b><br/>Financial reports<br/>Setting priorities"]
        leadership5["<b>Leadership</b><br/>Tech strategy<br/>Risk management<br/>Working with the CEO"]
    end
    L1 --> L2 --> L3 --> L4 --> L5
```

## The skills

### Level 1: Do your own work well

| Skill | Track | What it gives you |
|---|---|---|
| [Debugging](skills/tech/debugging.md) | Technology | Find the cause before you change the code |
| [Reading code](skills/tech/reading-code.md) | Technology | Find your way in a system you did not write |
| [Testing](skills/tech/testing.md) | Technology | Write tests that let you change code without fear |
| [Databases](skills/tech/databases.md) | Technology | Know what your queries do, and keep the data safe |
| [Security basics](skills/tech/security-basics.md) | Technology | Close the doors that attackers try first |
| [Asking for help](skills/people/asking-for-help.md) | People | Get unstuck without wasting anyone's time |
| [Knowing the customer](skills/business/knowing-the-customer.md) | Business | Understand who uses your work, and why |
| [Clear writing](skills/leadership/clear-writing.md) | Leadership | Write so that a busy person understands you |

### Level 2: Make others better

| Skill | Track | What it gives you |
|---|---|---|
| [Code review](skills/tech/code-review.md) | Technology | Catch what matters and leave the rest |
| [Safe releases](skills/tech/safe-releases.md) | Technology | Put changes live in small steps you can undo |
| [Observability](skills/tech/observability.md) | Technology | Know that something is wrong before a customer calls |
| [System design](skills/tech/system-design.md) | Technology | Choose a design you can explain and afford |
| [Giving feedback](skills/people/giving-feedback.md) | People | Say what you saw, soon enough to matter |
| [Pairing and mentoring](skills/people/pairing-and-mentoring.md) | People | Help someone learn to do it without you |
| [Estimating](skills/business/estimating.md) | Business | Give a date people can plan with |
| [Managing your time](skills/leadership/managing-your-time.md) | Leadership | Protect time for the work that needs thought |

### Level 3: Lead a team

| Skill | Track | What it gives you |
|---|---|---|
| [Incident response](skills/tech/incident-response.md) | Technology | Lead calmly when production is down |
| [Architecture decisions](skills/tech/architecture-decisions.md) | Technology | Decide the things that are expensive to undo |
| [Delegation](skills/people/delegation.md) | People | Hand over the result, and let go of the way |
| [One-to-ones](skills/people/one-to-ones.md) | People | Hear what people do not say in a group |
| [Hard conversations](skills/people/hard-conversations.md) | People | Say the difficult thing clearly and early |
| [Hiring](skills/people/hiring.md) | People | Choose people for the work they will do |
| [Saying no](skills/business/saying-no.md) | Business | Turn requests down and keep the relationship |
| [Business case](skills/business/business-case.md) | Business | Ask for money in a way people can say yes to |
| [Running meetings](skills/leadership/running-meetings.md) | Leadership | End with a decision, or do not meet |

### Level 4: Run a department

| Skill | Track | What it gives you |
|---|---|---|
| [Legacy systems](skills/tech/legacy-systems.md) | Technology | Replace old systems while they keep running |
| [Conflict](skills/people/conflict.md) | People | Settle disputes between people and teams |
| [Team design](skills/people/team-design.md) | People | Shape teams so they do not wait for each other |
| [Reading a budget](skills/business/reading-a-budget.md) | Business | Plan what your department costs, and explain it |
| [Build vs buy](skills/business/build-vs-buy.md) | Business | Decide what to own and what to rent |
| [Vendors and contracts](skills/business/vendors-and-contracts.md) | Business | Know what you signed and how to get out |
| [Presenting to leaders](skills/leadership/presenting-to-leaders.md) | Leadership | Get a decision in ten minutes |
| [Delivery metrics](skills/leadership/delivery-metrics.md) | Leadership | Use numbers without fooling yourself |
| [Leading change](skills/leadership/leading-change.md) | Leadership | Change how people work, and make it last |

### Level 5: Lead with the business

| Skill | Track | What it gives you |
|---|---|---|
| [Growing leaders](skills/people/growing-leaders.md) | People | Prepare people who can lead without you |
| [Financial reports](skills/business/financial-reports.md) | Business | Understand how the company is really doing |
| [Setting priorities](skills/business/priorities.md) | Business | Choose the few things that count |
| [Tech strategy](skills/leadership/tech-strategy.md) | Leadership | Say where technology is going, on one page |
| [Risk management](skills/leadership/risk-management.md) | Leadership | Know what could stop the company |
| [Working with the CEO](skills/leadership/working-with-the-ceo.md) | Leadership | Build trust with the person who depends on you |

## How to use it

Choose one skill. It is tempting to take five, and then nothing comes of any of them. Read the page, try what it suggests under "Practise it", and give it a few weeks of ordinary work.

The boxes under "You have it when" are there to keep you honest. Tick one only if you can think of something that really happened. If you like, ask a colleague whether they would tick it for you.

To keep track, fork this repo or copy [progress.md](progress.md).

The order is a suggestion. If you are asked to hire someone next week, go straight to [hiring](skills/people/hiring.md) and come back for the rest later. The levels follow what people normally meet first, and your company may do it quite differently.

## Do you need all 40?

No. You do not even have to want to become a CTO. The job is largely about people, money and decisions with half the facts, and there are many good careers that contain less of that. The skills in levels 1 to 3 will help you in any of them.

Even CTOs do not have all 40. They know which ones they lack, and they work with people who have them.

## Contribute

Has a page helped you, or did the exercise not work at all? Both are worth an issue. If you know a better exercise or a better link, send a pull request. The few rules are in [CONTRIBUTING.md](CONTRIBUTING.md).

If you want to find this again, give it a star.

## About the author

I am C.K. Giri, a Solution Architect and a CTO.

<!-- [CK STORY: which of these skills was the hardest for you to learn, and how you finally learned it] -->

I have written three books:

- *The CTO Mindset*: [about the book](https://github.com/ckgiri/the-cto-mindset), [Kindle on Amazon India](https://www.amazon.in/dp/B0HV2R1FZ5)
- *Ship Ugly First*: [about the book](https://github.com/ckgiri/ship-ugly-first), [Kindle on Amazon India](https://www.amazon.in/dp/B0HSFGT7Y1)
- *The Cost of Clever*: [about the book](https://github.com/ckgiri/the-cost-of-clever), [Kindle on Amazon India](https://www.amazon.in/dp/B0HTMFZWHN)

You can use everything here without them.

## License

[CC BY 4.0](LICENSE). Share it and change it, also for paid work, as long as you give credit, link to the license and say what you changed.
