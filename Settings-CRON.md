# Settings: CRON

## What this is for

Much of the module's work happens in the background, not while someone clicks:

- checking whether certificates have been issued, and delivering them,
- creating renewal invoices and sending reminders,
- updating prices and checking the catalogue,
- installing AutoInstall certificates.

All of that runs from **one cron line**. This screen shows whether that line is running, gives you the line to schedule, and lets you choose how often each job runs.

![Settings: CRON](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-cron.png)
*The live cron panel, the one cron line of the module, and a block per job.*

## When to change it

- Right after installation: schedule the cron line and check that the panel says it runs.
- Your server is under load and you want the status check to run less often.

## Recommended setup

- Schedule the module's own cron line, exactly as shown on this screen, as the user who owns the WHMCS files, with PHP 8.1 or newer.
- Keep every job at its default frequency.

> **Watch out:** never set **Renewals, reminders and expiry** to **never** while renewal invoices are on. No invoices or reminders would go out.

## How to

1. Copy the cron line shown on this screen.
2. Add it to the crontab of the user that owns the WHMCS files (in cPanel: **Cron Jobs**), for example every 5 minutes.
3. Reload this screen after a few minutes: the panel at the top shows what starts the jobs (the module's own cron line, the WHMCS cron, or nothing, and why) and when each job last ran.

Each job's block shows what it does, its state, its last run and how often it runs. More on each job: [CRON Jobs](CRON-Jobs).

## Field reference

| Setting | Choices | Default | Recommended |
|---------|---------|---------|-------------|
| Prices and catalogue update: how often it runs | every day, every week, every month, never | every day | every day |
| Order status sync: how often it runs | every 5 / 10 / 30 minutes, every hour, every 3 / 12 hours, every day, never | every 5 minutes | every 5 minutes |
| Renewals, reminders and expiry: how often it runs | every day, never | every day | every day |
| Validation details: how often it runs | every 6 / 12 hours, every day, never | every 12 hours | every 12 hours |
| AutoInstall queue (cPanel) | No choice: it runs every time the module's cron line starts. | | |

> **Tip:** a slower status sync means clients wait longer for their certificate after validation. 5 minutes is light on your server, because only pending orders are checked.

## Common questions

**The panel says the jobs don't run.**
Check that the cron line runs as the file owner with the right PHP version. See [CRON Jobs](CRON-Jobs) and [Troubleshooting](Troubleshooting).

**Can I use the WHMCS cron instead?**
The module's jobs also start from the WHMCS cron, but the module's own line runs them on their own schedule (for example the 5-minute status sync). Use the module's line.

## Related pages

- [CRON Jobs](CRON-Jobs)
- [How It Works](How-It-Works)
- [Settings](Settings)
