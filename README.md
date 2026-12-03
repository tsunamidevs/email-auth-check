# email-auth-check

A one-page SPF, DKIM and DMARC record check that runs in the browser.

**Use it:** https://tsunamidevs.github.io/email-auth-check/

Type a domain (or an email address) and the page reads its public DNS records over DNS-over-HTTPS (Cloudflare). Nothing is stored and no email is sent.

What it checks:

- **MX**: whether the domain receives mail.
- **SPF**: one record only, the 10-DNS-lookup limit (includes counted recursively), and the `all` qualifier (`+all`, `?all`, missing `all`).
- **DMARC**: one record only, the policy (`none`, `quarantine`, `reject`), `pct`, and whether a `rua` report address is set.
- **DKIM**: 30 common selectors (Google, Microsoft 365, Mailchimp, SendGrid, Zoho, Proton, Fastmail, HubSpot and others), with a wildcard-DNS guard and a key-size hint.

It ends with a short list of what to fix, in order.

## Limits

- DKIM is only found if the selector is one of the common ones tried. The exact selector is the `s=` value in the `DKIM-Signature` header of a message you sent.
- Correct records are one part of delivery. Inbox placement also depends on content, list quality, complaint rates and sending history.

## Many domains

For hundreds or thousands of domains with a grade per domain and CSV or JSON export, see the [bulk DMARC, SPF and DKIM checker](https://apify.com/dotcomdomain/email-domain-auth-audit).

## License

MIT
