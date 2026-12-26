# Security basics

**Close the doors that attackers try first.**

Level 1: Do your own work well · Technology

You do not have to become a security expert to stop most of the ordinary trouble. Attackers try the simple things first, because the simple things so often work.

Treat everything that comes from outside as text and never as an instruction. Check on the server who is asking and whether they may have this particular record. Keep keys and passwords out of the repository, and if one gets in there, replace it, since deleting the commit does not make it secret again. And install updates while they are still small.

## The invoice with the wrong number
Here is the hole from the exercise below, in a few lines:

```js
// anyone who is logged in can read any invoice
const invoice = await db.invoice.find(req.params.id);

// only the owner can read it
const invoice = await db.invoice.findFirst({
  where: { id: req.params.id, customerId: req.user.customerId },
});
if (!invoice) return res.status(404).end();
```

The first version checks that you are somebody. The second checks that it is yours. It is easy to miss, as everything looks right when you test with your own account, and no scanner knows which invoice belongs to whom.

## Practise it

Log in to your own application as an ordinary user and change the number in the address of an invoice. Do you get to see somebody else's? Try the same thing on the API. It takes ten minutes, and it is one of the most common holes there is.

## If a secret gets out
Someone has committed a password to a public repository. The order of the steps matters:

1. Make the old one useless. Create a new key and switch the old one off.
2. Look in the logs to see whether it was used by anyone in the meantime.
3. Tell the person who is responsible for security, even if it seems to have gone well.
4. Then clean the history, if it is still worth it.

Many people begin with step four. By then a program may have copied the key already, since public repositories are searched for exactly this all the time.

Never punish anyone for reporting such a thing. You want to hear about the next one after five minutes.

## You have it when

- [ ] In a review, you notice a missing permission check.
- [ ] You know where your team keeps its secrets, and how to replace one today if you had to.

## Read more

- [OWASP Top 10](https://top10.owasp.org/): the ten most serious risks for web applications.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/): a short guide for each topic, to have open while you work.
- [Web Security Academy](https://portswigger.net/web-security) (PortSwigger, free): learn to attack practice sites, and you will see your own with other eyes.
- [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) (OWASP): how to check who may do what.
- [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) (OWASP): where keys belong and how to replace them.
- [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) (GitHub Docs): how to clean the history, and why that alone is not enough.

---

[Back to the roadmap](../../README.md)
