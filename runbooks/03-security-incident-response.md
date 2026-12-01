# Runbook: Security Incident Response

**Use for:** phishing clicks, EDR alerts, suspicious sign-ins, exposed secrets, malware, account takeover, data shared with the wrong people.
**Lost or stolen device?** Use the [Lost or stolen device runbook](04-lost-or-stolen-device.md).

## Severity

| Level | Examples | Response |
|---|---|---|
| **SEV1 - Critical** | Active account takeover, ransomware, customer data exposed, admin account compromised | Immediately, 24/7. Page the IT/Security on-call and notify management. |
| **SEV2 - High** | EDR alert on one device, a user entered credentials on a phishing page, an exposed API key | Within 1 hour |
| **SEV3 - Medium** | A phishing email reported but not clicked, a suspicious but blocked sign-in | Same business day |

When unsure, pick the higher severity. Downgrading later is cheap.

## 1. Contain (first 15-60 minutes)

Pick what fits:

- **Compromised account:** reset the password, **sign out of all sessions**, revoke OAuth tokens and app passwords, re-enroll 2SV, check mail forwarding rules and filters, check recent sign-in locations
- **Infected device:** **isolate it in the EDR console** (it stays online for investigation), and ask the user to stop using it but leave it switched on. Give them a loaner.
- **Phishing campaign:** delete the email from every mailbox (Gmail investigation tool), block the sender and domain, and find who clicked
- **Exposed secret:** rotate it now, then check logs for any use since it was exposed
- **Wrongly shared data:** remove the sharing, record who accessed it in the meantime

## 2. Investigate

- Timeline: what happened, when, which accounts, devices and data were involved
- Sources: Google Workspace audit logs, EDR console, MDM, SSO logs, the apps involved
- Scope: is anyone else affected? Same sender, same IP, same malware hash?
- Keep evidence: export the logs before they roll over. Don't wipe devices until the investigation is done.

## 3. Recover

- Clean or reimage the device and return it only when the EDR scan is clean
- Restore access step by step, with fresh credentials
- Watch the affected accounts more closely for 14 days

## 4. Communicate

- **The affected user:** calm, short, no blame. Tell them what to do, not the technical details.
- **Management:** for SEV1 and SEV2, a short update every few hours: what we know, what we've done, what's next.
- **Legal / DPO:** if personal data may have been exposed. Breach notification deadlines can be short (e.g. 72 hours under GDPR).
- **Never** discuss an active incident in public channels.

## 5. Learn (within 5 business days)

Write a short blameless post-incident review covering the timeline, root cause, what worked, what didn't, and **action items with owners and dates**. Track the action items until they're done.

## Contact sheet

| Role | Name | Phone | Backup |
|---|---|---|---|
| IT / Security on-call | [name] | [phone] | [name] |
| Management | [name] | [phone] | [name] |
| Legal / DPO | [name] | [phone] | |
| EDR vendor support | | [phone / portal] | |
| Cyber insurance hotline | | [phone] | |
