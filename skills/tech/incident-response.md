# Incident response

**Lead calmly when production is down.**

Level 3: Lead a team · Technology · Learn first: [Observability](../tech/observability.md)

In an incident, the technical problem is only half of it. Six people are looking at the same log, two are changing things without telling anyone, and the head of sales is asking for news every three minutes.

What helps is to give people roles, even in a team of four. One person leads and does not touch the keyboard. One or two repair. One talks to everybody else. And first of all you stop the damage. The cause can wait until customers can work again.

## Practise it

Play through an incident with your team on a quiet afternoon. Somebody invents a fault, and the others say what they would do and where they would look. You will discover that two people do not have access to anything. It is good to learn that today.

After the next real one, sit down within a few days and talk about what made it possible, without looking for a culprit.

## You have it when

- [ ] You have led an incident without fixing it yourself.
- [ ] Something in your system is better today because of what you learned from an outage.

## Read more

- [Incident Response Guide](https://docs.pagerduty.com/ops-guides/incident-response-guide) (PagerDuty): roles and steps, written down by people who do this every day.
- [Postmortem Culture](https://sre.google/sre-book/postmortem-culture/) (Google SRE book): how to learn from failure without blaming.
- [Postmortem of the database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) (GitLab): an open account of a very bad night.

---

Next: [Risk management](../leadership/risk-management.md) · [Back to the roadmap](../../README.md)
