# Observability

**Know that something is wrong before a customer calls.**

Level 2: Make others better · Technology · Learn first: [Safe releases](../tech/safe-releases.md)

How do you find out that your system is broken? If the honest answer is that somebody phones, this is the page for you.

Measure what the user feels before you measure the machine. Can people log in, can they pay, how long do they wait? A processor at 90 percent may be perfectly fine, and a processor at 5 percent may mean that no requests are arriving any more. Then make sure that an alert means something. If it does not ask anybody to act, it belongs on a chart and not on a phone.

## Practise it

Take one feature that you own and imagine it failing silently at two in the morning. What would you want to see at eight? Build that chart, and one alert to go with it. After a month, look at how often the alert fired, and how often it was right.

## You have it when

- [ ] You have noticed a problem and fixed it before anyone reported it.
- [ ] Your team has deleted alerts because they were useless.

## Read more

- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) (Google SRE book): what to measure and what deserves to wake someone.

---

Next: [Incident response](../tech/incident-response.md), [Delivery metrics](../leadership/delivery-metrics.md) · [Back to the roadmap](../../README.md)
