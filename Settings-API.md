# Settings: API

## What this is for

The module buys certificates from your GoGetSSL account on your clients' behalf. This screen is where you tell it which account to use. Without working credentials nothing can be imported, ordered or synchronised.

You can also connect a **TheSSLStore** account. That adds products GoGetSSL does not sell itself (currently **CodeGuard** website backup and **mark certificates** VMC / CMC) to your Products page.

![Settings: API](https://raw.githubusercontent.com/wiki/gogetssl/whmcs/images/settings-api.png)
*The GoGetSSL account and the optional TheSSLStore connection.*

## When to change it

- You first set it up: the [Setup Wizard](Setup-Wizard) fills this screen for you.
- You generated a new Auth Token in your GoGetSSL account (for example after a staff change).
- You want to sell CodeGuard or mark certificates (VMC / CMC).

## Recommended setup

- Enter your **Partner Code** and **Auth Token**. Use **Test Connection** before you save.
- Leave **Connect TheSSLStore products** off unless you actually want to sell CodeGuard or mark certificates. Fewer accounts means fewer credentials to keep safe.

## How to change the Auth Token

1. Type the new token into **Auth Token**. The field shows `************` for the saved one; leave it empty to keep it.
2. Click **Test Connection**. It tests what is in the form without saving it, and says "Nothing is saved yet" when the form differs from what is stored.
3. Click **Save changes**. The module tests again and saves only if the test passes.

## Field reference

### GoGetSSL API Settings

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Partner Code | The partner code of your GoGetSSL account. | Empty | Your account's code |
| Auth Token (leave empty to keep the saved one) | The auth token of your GoGetSSL account. A saved token is never shown again; type a new one to replace it. | Empty | Your account's token |

### Connect TheSSLStore products

Products both vendors sell are never offered from TheSSLStore, so nothing is imported twice.

| Setting | What it does | Default | Recommended |
|---------|-------------|---------|-------------|
| Connect | On: those products appear on the Products page for import. Off: they are hidden again. You can switch it off only while none of them is a WHMCS product. | Off | Off, unless you sell CodeGuard or mark certificates |
| Live Partner Code / Live Auth Token | The live credentials of your TheSSLStore account. | Empty | |
| Sandbox Partner Code / Sandbox Auth Token | The test credentials, used when Operation Mode is the test mode. | Empty | |
| Operation Mode | Live or test mode for the TheSSLStore account. | Live | Live once tested |

### Buttons

| Button | What it does |
|--------|-------------|
| Test Connection | Tests the credentials in the form without saving them. |
| Save changes | Tests and saves. If an account fails, nothing is saved: correct it and save again. |

With **Connect** on, both buttons work on both accounts and show the result of each one separately.

## Common questions

**Where do I find my Partner Code and Auth Token?**
In your GoGetSSL account, in the API section. Ask your GoGetSSL partner manager if you can't find them.

**The test fails although the token is right.**
Your server must be able to reach the GoGetSSL API over HTTPS (port 443). See [Troubleshooting](Troubleshooting).

**Can I switch to another GoGetSSL account?**
Yes, but existing orders stay in the account they were bought in. The module can no longer manage them from the new account.

## Related pages

- [Setup Wizard](Setup-Wizard)
- [Other Products: CodeGuard](Other-Products)
- [Settings](Settings)
