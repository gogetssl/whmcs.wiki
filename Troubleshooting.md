# Troubleshooting

Something is not working? This section is organized by symptom: find what you see, read the likely cause, apply the fix. Most problems come down to four things, so check them first:

1. **Is the cron running?** The dashboard says so in **System health**. Without it nothing happens by itself. See [CRON Jobs](CRON-Jobs).
2. **Is your GoGetSSL balance enough?** A purchase without funds leaves the service Pending.
3. **Is there a CAA record blocking the certificate authority?** The admin service tab shows it.
4. **What does the order itself say?** Click **Sync Certificate** on the [admin service tab](Admin-Service-Tab), then read the [Certificate Log](Certificate-Log-and-Logs).

## Pick your topic

| Topic | Typical questions |
|-------|-------------------|
| [Setup and Cron](Troubleshooting-Setup-and-Cron) | Test Connection fails, storage folders, permissions, cron not running, certificates arrive late, e-mails not sent, logs and debugging. |
| [Orders and Validation](Troubleshooting-Orders-and-Validation) | Service stays Pending, client cannot submit, validation stuck, approval e-mail missing, DNS or file not accepted, issued at GoGetSSL but not in WHMCS. |
| [Pricing and Renewals](Troubleshooting-Pricing-and-Renewals) | Prices changed by themselves, wrong currency, red prices, no renewal invoice, two invoices, unpaid services, subscription charges. |
| [AutoInstall and Updates](Troubleshooting-AutoInstall-and-Updates) | AutoInstall certificate errors, tasks in Error, domain not found, update not possible, errors after an update. |

## Still stuck?

Collect the details described in [What to send to GoGetSSL support](Certificate-Log-and-Logs#what-to-send-to-gogetssl-support) and use **Send report** on the [Dashboard](Dashboard#how-to-send-a-report-to-gogetssl-support).
