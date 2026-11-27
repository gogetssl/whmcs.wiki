# Settings: Email notifications

## What this is for

The module sends clients e-mails at key moments: configuration needed, certificate issued, validation reminders, expiry reminders, renewal details, and so on. This screen lists all of them in one place, so you can switch off the ones you don't want to send without searching through WHMCS e-mail templates.

![Settings: Email notifications](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-email.png)
*Every e-mail the module sends, with its status and an Enable / Disable button.*

## When to change it

- You send your own e-mail for a step (for example from another system) and don't want the client to get two.
- You want to see at a glance which e-mails you have edited.

## Recommended setup

- Keep everything enabled until you have a reason to switch something off. Clients rely on these e-mails to finish validation and to renew.
- Before go-live, open each **client** e-mail with **Edit** and check the wording, your company name and the signature. Then use **Send test** on the Emails page.

> **Watch out:** switching off "certificate issued" or the expiry reminders means clients get no word from you at those moments. Expiry reminders are sent only when reminder days are set on [SSL Certificates: Renewals](Settings-SSL-Renewals).

## Field reference

The list shows every e-mail the module sends to clients, grouped as on the Emails page.

| Column / button | What it shows or does |
|-----------------|----------------------|
| Sent when | The moment the e-mail is sent. |
| Status | **Enabled**, **Disabled**, **Not sent** (by this version) or **Edited** (you changed the text). |
| Enable / Disable | Switches the e-mail on or off. |
| Edit | Opens the e-mail on the Emails page. |

**Default:** all e-mails are enabled.

## Common questions

**Where do I change the text of an e-mail?**
On the [Email Templates](Email-Templates) page (the **Edit** button takes you there).

**A client says they never got the issued e-mail.**
Check that it is **Enabled** here, then check WHMCS's e-mail log (**System Logs > Email Message Log**).

## Related pages

- [Email Templates](Email-Templates)
- [Settings](Settings)
