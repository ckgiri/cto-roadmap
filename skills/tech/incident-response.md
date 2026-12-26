# Incident response

**Lead calmly when production is down.**

Level 3: Lead a team · Technology · Learn first: [Observability](../tech/observability.md)

In an incident, the technical problem is only half of it. Six people are looking at the same log, two are changing things without telling anyone, and the head of sales is asking for news every three minutes.

What helps is to give people roles, even in a team of four. One person leads and does not touch the keyboard. One or two repair. One talks to everybody else. And first of all you stop the damage. The cause can wait until customers can work again.

## A real case: Cloudflare, 2 July 2019
On that day Cloudflare released a new firewall rule. It contained a regular expression that used up the processors on its servers all over the world, and visitors to its customers' sites saw error pages. Cloudflare's CTO at the time [wrote about it in detail](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/), and tells how he ran out of a meeting when he heard that 80 percent of the traffic had gone.

Read it with two questions in mind. What had to come together for one line to do so much damage? And which of the changes that they list afterwards would also be good for you? You will notice that the report does not stop at the person who wrote the rule.

## Practise it

Play through an incident with your team on a quiet afternoon. Somebody invents a fault, and the others say what they would do and where they would look. You will discover that two people do not have access to anything. It is good to learn that today.

After the next real one, sit down within a few days and talk about what made it possible, without looking for a culprit.

## What to write while it is burning
People outside the room can bear bad news. What they cannot bear is silence. A first message may be as short as this one, which is invented:

> 14:10. Customers cannot pay by card at the moment. Bank transfer works. We are switching back to the version from this morning. Next message at 14:30, even if there is nothing new.

It says what is broken, what still works, what you are doing, and when you will write again. Then keep to the time. Somebody who knows that news will come at half past two does not call at a quarter past.

Write down the times as you go, if only in the chat. Afterwards, everybody remembers a different order of events.

## You have it when

- [ ] You have led an incident without fixing it yourself.
- [ ] Something in your system is better today because of what you learned from an outage.

## Read more

- [Incident Response Guide](https://docs.pagerduty.com/ops-guides/incident-response-guide) (PagerDuty): roles and steps, written down by people who do this every day.
- [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/) (Google SRE book): how to learn from failure without blaming.
- [Postmortem of the database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) (GitLab): an open account of a very bad night.
- [Managing Incidents](https://sre.google/sre-book/managing-incidents/) (Google SRE book): one incident told twice, badly managed and well managed.
- [Incident Management Handbook](https://www.atlassian.com/incident-management/handbook) (Atlassian): a complete process that you can shorten for a small team.
- [How Complex Systems Fail](https://how.complexsystems.fail/) (Richard Cook): a few pages on why there is seldom a single cause.
- [A collection of post-mortems](https://github.com/danluu/post-mortems) (Dan Luu): public reports from many companies, good material for practice.
- [Summary of the Amazon S3 Service Disruption](https://aws.amazon.com/message/41926/) (AWS): a mistyped command in 2017, and what was changed afterwards.

---

Next: [Risk management](../leadership/risk-management.md) · [Back to the roadmap](../../README.md)
