# Startup IT Playbook

**Ready-to-use IT policies, runbooks and a 90-day plan for building IT from scratch at a startup.**

This is the documentation I'd want on day one as the first IT hire. It's based on building and running IT operations from zero for a 100+ person company split between the US and Israel: Google Workspace as the identity provider, MDM and EDR on every device, a password manager, zero-trust remote access, and a company-wide AI rollout.

Everything is written to be **short enough that people actually read it**, and specific enough to act on.

---

## What's inside

### [The first 90 days](90-day-it-from-scratch.md)
A step-by-step plan: see everything and close the biggest holes (days 1-30), build the identity and device foundation (31-60), then policies, runbooks and automation (61-90). Each phase ends with a deliverable, and there are monthly metrics to report to management.

### Policies
| Policy | Covers |
|---|---|
| [Acceptable Use](policies/01-acceptable-use.md) | The 10 rules everyone follows, and what IT can and can't see |
| [Identity & Access](policies/02-identity-and-access.md) | SSO, 2SV, admin accounts, joiner-mover-leaver, access requests and approvals, quarterly access reviews |
| [Devices & Endpoints](policies/03-devices-and-endpoints.md) | MDM baseline, encryption, EDR, updates, BYOD, travel, end of life |
| [Passwords & Credentials](policies/04-passwords-and-credentials.md) | The password manager, shared credentials, API keys, exposed secrets, identity checks for resets |
| [AI Tools](policies/05-ai-tools.md) | Approved tools, which data can go where, API keys, AI agents, requesting new tools |

### Runbooks
| Runbook | When |
|---|---|
| [Onboarding](runbooks/01-onboarding.md) | New hire signed, from T-5 days to the day-7 check |
| [Offboarding](runbooks/02-offboarding.md) | Exit confirmed by HR, with cutoff rules, order of access removal, devices and legal hold |
| [Security Incident Response](runbooks/03-security-incident-response.md) | Phishing, EDR alerts, account takeover, exposed secrets, with severity levels and a contact sheet |
| [Lost or Stolen Device](runbooks/04-lost-or-stolen-device.md) | The first 15 minutes, the first hour, and when to wipe |

## How to use it

1. Copy the files into your wiki (Confluence, Notion, Google Docs) or fork this repo.
2. Replace everything in [square brackets] with your company's names, tools and contacts.
3. Have management approve the policies, then get every employee to acknowledge them during onboarding.
4. Review every policy once a year, and the AI policy every 6 months.

These are templates, not legal advice. Check data-protection and employment-law requirements for your countries with your legal counsel.

## Related projects

- **[Workspace JML Kit](https://github.com/yaronwainberg/workspace-jml-kit):** automates the onboarding and offboarding runbooks for Google Workspace
- **[AI IT-Ops Agents](https://github.com/yaronwainberg/ai-it-ops-agents):** an AI offboarding agent and ticket-triage assistant, tested live on Jira Service Management

---

Built by **Yaron Wainberg**, IT Manager · [LinkedIn](https://www.linkedin.com/in/yaron-wainberg-b18b4115)

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Free to use and adapt, with credit.
