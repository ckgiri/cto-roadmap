# Observability

**Know that something is wrong before a customer calls.**

Level 2: Make others better · Technology · Learn first: [Safe releases](../tech/safe-releases.md)

How do you find out that your system is broken? If the honest answer is that somebody phones, this is the page for you.

Measure what the user feels before you measure the machine. Can people log in, can they pay, how long do they wait? A processor at 90 percent may be perfectly fine, and a processor at 5 percent may mean that no requests are arriving any more. Then make sure that an alert means something. If it does not ask anybody to act, it belongs on a chart and not on a phone.

## A made-up example
A travel site has forty charts. On a Tuesday, bookings stop for three hours, and all forty stay green. The servers are bored, the memory is fine, the error rate is zero. It turns out that a change to the page has hidden the "Book" button on small screens. Nothing failed, because nothing was asked for.

One simple chart would have caught it: bookings per ten minutes, with last week's line behind it. It does not know anything about servers. It only knows that a Tuesday at eleven normally looks different.

## Practise it

Take one feature that you own and imagine it failing silently at two in the morning. What would you want to see at eight? Build that chart, and one alert to go with it. After a month, look at how often the alert fired, and how often it was right.

## Four things to measure first
Google's book on running services suggests four signals for anything that answers requests:

| Signal | The question behind it |
|---|---|
| Latency | How long do people wait? |
| Traffic | How much is being asked of us? |
| Errors | How much of it goes wrong? |
| Saturation | How close are we to being full? |

Add one number from the business, such as orders or logins, and you have a good first page. For response times, look at the slowest five percent and not at the average. The average can look fine while one customer in twenty gives up.

Then add an identifier to each request and write it into every log line. The day when you have to follow one order through five services, you will be glad of it.

## You have it when

- [ ] You have noticed a problem and fixed it before anyone reported it.
- [ ] Your team has deleted alerts because they were useless.

## Read more

- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) (Google SRE book): what to measure and what deserves to wake someone.
- [Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/) (OpenTelemetry): what logs, metrics and traces are, in simple words.
- [The RED Method](https://grafana.com/blog/the-red-method-how-to-instrument-your-services/) (Grafana Labs): three numbers to measure for each service.
- [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/) (Google SRE book): how to decide what is good enough.
- [Alerting](https://prometheus.io/docs/practices/alerting/) (Prometheus documentation): a short page on which alerts are worth having.

---

Next: [Incident response](../tech/incident-response.md), [Delivery metrics](../leadership/delivery-metrics.md) · [Back to the roadmap](../../README.md)
