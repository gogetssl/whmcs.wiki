# AutoInstall SSL (cPanel)

AutoInstall lets a client get a certificate on their cPanel hosting without touching a CSR, a validation file or the SSL/TLS page of cPanel. When the client chooses **Autoinstall (via cPanel)** during setup, the module creates the key and CSR, puts the validation file or DNS record into the client's cPanel account, waits for the certificate, installs it, and later reissues and renews it automatically.

> **Tip** - AutoInstall here means installing **certificate orders** on cPanel through WHMCS. It is different from the **Plan + Automate** subscriptions, which use GoGetSSL's own AutoInstall SSL agent; see [ACME and Plan + Automate](ACME-and-Plan-Automate).

## When to offer it

AutoInstall pays off whenever your clients host with you on cPanel:

- **Fewer tickets** - no "where is my CSR", "where do I upload the file", "how do I install this" questions.
- **No missed reissues** - in multi-year orders the next certificate is reissued and installed automatically before the old one expires.
- **Renewals install themselves** - after a paid renewal the new certificate is validated and installed without the client.

It is not available for clients hosted elsewhere, for domains that are not on one of their cPanel accounts with you, or for Public IP certificates. Those clients use manual enrollment, and can still use **Install on server** later if the domain is on a cPanel account with you.

## Recommended setup

| Setting ([Settings > Automated SSL](Settings-Automated-SSL)) | Recommended | Why |
|-----|-----|-----|
| Allow cPanel servers with a self-signed certificate | **Off** (the default) | Fix the WHM hostname certificate instead; the setting is about your WHM servers, not your clients' sites. |
| Auto Reissue Days Before Expiration | **7** (the default) to 10 | Enough time for validation and a retry before the old certificate expires. |
| Wildcard DNS Validation Timeout | **65 minutes** (the default) | After that the module switches a stuck wildcard to e-mail validation. |
| AutoInstall Report E-mail | **On** (the default) | One daily e-mail with what was installed and what failed. |

## What it needs

- The client has an active hosting service with you on a **cPanel/WHM server** that is set up in WHMCS (**System Settings > Servers**) with an API token or password.
- The domain to secure is a domain of that cPanel account.
- WHMCS can reach the WHM API of the server. By default the server's own WHM certificate must be valid for its host name. A server with a self-signed or expired certificate, or added to WHMCS by IP address, fails with a certificate error unless you turn on **Allow cPanel servers with a self-signed certificate** in [Settings > Automated SSL](Settings-Automated-SSL).

## How the client uses it

1. On the setup page the client chooses **Autoinstall (via cPanel)**.
2. They choose the **Domain** from the list of domains of their cPanel accounts. **Domain list not up to date? Refresh the list** reads it again. If the domain is missing, **My domain is not listed (switch to manual)** switches to manual enrollment.
3. For wildcard products they tick **Wildcard certificate**.
4. They choose additional domains, if the product has them. The list offers the cPanel domains, including their www names. A note says whether the www name of the main domain is included automatically.
5. They choose a validation method:
   - **HTTP File / HTTPS File** - "The validation file will be uploaded to your cPanel account automatically."
   - **DNS Record** - "The DNS validation record will be created automatically in the DNS zone of your cPanel account." The client can set a **Fallback email for DNS validation**: if DNS validation cannot be completed, the method is switched to e-mail with this address.
   - **Email** - the client approves the e-mail as usual.
6. They submit. The page says "AutoInstall SSL - Validation In Progress". For OV/EV it adds that the certificate authority will contact the admin contact.

## What happens next (automatic)

The **AutoInstall queue** job runs every time the module's cron line starts (every 5 minutes):

1. **Validate** - places the validation file in the site's `/.well-known/pki-validation/` folder or the record in the cPanel DNS zone, and waits until GoGetSSL has issued the certificate.
2. **Install** - puts the issued certificate, its key and CA bundle on the hosting account. The client gets "Certificate Installed".
3. **Reissue** - the certificate is reissued automatically **Auto Reissue Days Before Expiration** days before it expires (7 by default), as long as the order continues, and installed again. Clients of AutoInstall services do not get the "Reissue" reminder.
4. **Renewal** - after a paid renewal the new certificate is validated and installed the same way. The client gets "Renewal Started" and "Renewal Complete".

Wildcard names can only be validated by DNS or e-mail. If DNS validation of a wildcard is not completed within **Wildcard DNS Validation Timeout** (65 minutes by default), for example because the domain uses external DNS servers, the module switches to e-mail validation and the client gets "DNS Validation Switched to Email".

The client's service page has an **AutoInstall (cPanel)** box: waiting for validation, installed on <domain>, or failed with the last error, and **Show AutoInstall log**.

## Install on server (for manual certificates)

A certificate configured manually can also be installed with one click: on the issued page the client clicks **Install on server**, chooses the domain and confirms. The module checks that the private key belongs to the certificate and installs it on the cPanel account that hosts the domain. Later reissues and renewals are then installed automatically too.

If the client reissues with their own new CSR, the automatic installation is turned off (the module does not have the new key). The reissue form offers to keep it: "generate the CSR from the key of the installed certificate".

## Automation Queue page

**More > Automation Queue** is the work list of AutoInstall. It only shows what the automation did; it does not change prices or orders.

| Column | Meaning |
|--------|---------|
| Service, Domain | The service and the domain the task is for. |
| Type | **Validate** (waits until the certificate is issued, then creates an Install task), **Install** (puts the certificate on the hosting account), **Reissue** (replaces a certificate close to expiry). |
| Status | **Pending** waits for the next cron run, **Processing** is running now, **Done** is finished, **Cancelled** was replaced by a newer task, **Error** failed too often. |
| Attempts | A failed task is retried up to 5 times, then it gets the Error status and stops. |
| Message | The last result or error. |

### How to retry a failed task

1. Read the **Message** of the task and fix the cause (server unreachable, domain removed from cPanel, WHM certificate error ...).
2. Click **Reset Task** and confirm. The task becomes Pending with its attempts cleared, and the next cron run processes it.

## AutoInstall report e-mail

With **AutoInstall Report E-mail** on (default), the administrators get a daily e-mail listing the certificates AutoInstall installed (new orders, renewals, automatic reissues), the ones that failed and must be installed by hand, with the reason, and the ones still waiting for validation after 3 days. Each line links to the service. No news, no e-mail.

## Changing the install target

On the [admin service tab](Admin-Service-Tab), **Install Target** is the domain the certificate is installed on. Changing it for an AutoInstall service queues the installation again.

## When something goes wrong

Domain not found, certificate errors when connecting to WHM, tasks in Error, wildcards switched to e-mail, automatic installation turned off: see [Troubleshooting: AutoInstall and Updates](Troubleshooting-AutoInstall-and-Updates#autoinstall).

## Related pages

- [Issue, Install and Reissue](Issue-Install-Reissue)
- [Settings > Automated SSL](Settings-Automated-SSL)
- [Domain Validation](Domain-Validation)
