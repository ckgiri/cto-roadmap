# Security basics

**Close the doors that attackers try first.**

Level 1: Do your own work well · Technology

You do not have to become a security expert to stop most of the ordinary trouble. Attackers try the simple things first, because the simple things so often work.

Treat everything that comes from outside as text and never as an instruction. Check on the server who is asking and whether they may have this particular record. Keep keys and passwords out of the repository, and if one gets in there, replace it, since deleting the commit does not make it secret again. And install updates while they are still small.

## Practise it

Log in to your own application as an ordinary user and change the number in the address of an invoice. Do you get to see somebody else's? Try the same thing on the API. It takes ten minutes, and it is one of the most common holes there is.

## You have it when

- [ ] In a review, you notice a missing permission check.
- [ ] You know where your team keeps its secrets, and how to replace one today if you had to.

## Read more

- [OWASP Top 10](https://top10.owasp.org/): the ten most serious risks for web applications.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): a short guide for each topic, to have open while you work.

---

[Back to the roadmap](../../README.md)
