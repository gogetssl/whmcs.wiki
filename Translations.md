# Translations

Clients trust a certificate order more when the pages and e-mails are in their own language. The module follows the language of the person who sees it: clients get the client area and e-mails in their WHMCS language, administrators get the admin pages in their admin language. Where the module has no translation, English is shown.

This page lists the languages included, explains which files hold which texts, and how to change a text or add a language without losing it on the next update.

> **Tip** - Translate the e-mails and the Issued SSL message first: they reach every client. The client area pages are already translated into six languages.

## Languages included

| Area | Languages |
|------|-----------|
| Client area (service pages, SSL configuration, ACME page, SSL Tools, Contact Details, client error messages) | English, German, French, Spanish, Czech, Danish |
| Admin service tab and module buttons | English, German, French, Spanish, Czech, Danish |
| Admin pages of the addon | English, German, Danish |
| E-mails | One Default text per e-mail; add languages on the [Emails](Email-Templates#languages) page |
| Issued SSL messages (Sectigo / DigiCert) | Built-in texts for the client area languages; other WHMCS languages show English until you translate them in Settings |

## Language files

| Texts | Module files | Your overrides |
|-------|--------------|----------------|
| Client area | `modules/servers/GGSModule/langs/<language>.php` | `modules/servers/GGSModule/langs/overrides/<language>.php` |
| Admin service tab, module buttons | `modules/servers/GGSModule/langs/admin/<language>.php` | `modules/servers/GGSModule/langs/admin/overrides/<language>.php` |
| Admin pages of the addon | `modules/addons/GGSModule/langs/<language>.php` | `modules/addons/GGSModule/overrides/langs/<language>.php` |

The module reads English first, then the user's language, then your override file. So a language file needs only the texts it translates, and an override file only the texts you change. Files are named after the WHMCS language (`english.php`, `german.php`, `french.php`, `spanish.php`, `czech.php`, `danish.php`, `dutch.php` ...).

## How to change a text

1. Find the text in the module's English file (search for the wording you see).
2. Create the override file for the language you want to change (for example `langs/overrides/german.php`).
3. Copy only that key into it and change the value.
4. Reload the page.

Examples are on the [Customization](Customization#texts-language-overrides) page.

## How to add a language

1. Copy the module's `english.php` of the area you want to translate to `overrides/<language>.php` (for example `modules/servers/GGSModule/langs/overrides/dutch.php`).
2. Translate the values. Keep the keys and the placeholders (`%s`, `%d`, `:name:`, `:date`) unchanged; HTML in a text may stay.
3. Clients or admins with that WHMCS language now see your texts.

Translations in the overrides folders survive updates. When a new version adds texts, they appear in English until you add them to your file.

## Texts you translate in the admin area

- **E-mails**: on the Emails page, open an e-mail, **Add language**, translate subject and text, save.
- **Issued SSL Message** per brand and language: in [Settings > SSL Certificates](Settings-SSL-Certificates) (Client Messages), choose the brand and the language. Languages without a built-in translation show the English text for you to translate.
- **Processing Guide**, agreement texts and the price change e-mail are one text for all languages; write them in the language of most of your clients, or keep them short.

## Related pages

- [Customization](Customization)
- [Email Templates](Email-Templates)
