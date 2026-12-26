# Risk management

**Know what could stop the company.**

Level 5: Lead with the business · Leadership · Learn first: [Incident response](../tech/incident-response.md), [Financial reports](../business/financial-reports.md)

Every company has a few things that could put it out of action for a week. The backup that has never been restored. The one colleague who understands the invoices. The supplier without whom nothing works. People in the building know about them, and it is often assumed that the leadership knows as well.

Write them down with an owner and a next step. You cannot remove them all, and some are too expensive to remove. Then the company should decide to live with them, openly, and not find out later that you had been worried for years.

## A list you can work with
Invented, for a company with 60 people:

| Risk | What would happen | Owner | Next step |
|---|---|---|---|
| Backups have never been restored | Orders are lost for good | Tom | Restore test on 12 May |
| Only Maria knows the invoice export | No invoices if she is away | Ana | Two people learn it by June |
| Payment provider goes down | No sales for that time | Jonas | Accept, look again in autumn |
| Former staff still have accounts | Data could leak | Priya | Go through the list this week |

The third line is the interesting one. Accepting a risk is a decision too, provided that it has been said aloud and that somebody looks at it again. A risk with no owner is only a worry.

## Practise it

Take the risk that everyone says is under control, and test it. Restore the backup on an empty machine, with a stopwatch. If it works, you know how long it takes. If it does not, you have found out on a good day.

## How GitLab lost its safety nets
In the [report on the outage of 2017](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/), you can read how several precautions failed quietly. The daily backup used a different version of the database tools than the server did, so it broke off with an error. There were e-mails about such errors, but the receiving side rejected them. In the end they used a snapshot that was six hours old.

Each part had been set up by careful people. What was missing was somebody who regularly asked, "Did it work yesterday?" So for each of your safeguards, find out how you would notice that it had stopped. If the answer is that you would get a mail, check that the mail arrives.

## You have it when

- [ ] You tested a safeguard, it failed, and it works now.
- [ ] The leadership team can name the three largest technology risks.

## Read more

- [Postmortem of the database outage of January 31](https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/) (GitLab): what it looks like when the backups are missing.
- [CIS Controls](https://www.cisecurity.org/controls): a list of security basics to compare yourself with.
- [Cyber Security Toolkit for Boards](https://www.ncsc.gov.uk/collection/board-toolkit) (UK NCSC): how to talk about security with a board.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework): a structure for managing security risk.
- [Data Integrity](https://sre.google/sre-book/data-integrity/) (Google SRE book): why restoring matters and backups alone do not.
- [Embracing Risk](https://sre.google/sre-book/embracing-risk/) (Google SRE book): how much failure is acceptable, and who decides.
- [Risk management](https://www.ncsc.gov.uk/collection/risk-management) (UK NCSC): how to begin with cyber risks.
- [Bus factor](https://en.wikipedia.org/wiki/Bus_factor) (Wikipedia): how many people have to be missing before a project stops.
- [StopRansomware Guide](https://www.cisa.gov/stopransomware/ransomware-guide) (US CISA): what to prepare before an attack, and what to do in one.
- [Where to stash your organizational risk?](https://lethain.com/organizational-risk/) (Will Larson): which risks to work on now and which to leave for later.

---

[Back to the roadmap](../../README.md)
