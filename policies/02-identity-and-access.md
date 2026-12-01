# Identity & Access Control Policy

**Applies to:** all systems that hold [Company] data
**Owner:** IT · **Review:** every 12 months · **Version:** 1.0

## Principles

- **One identity per person.** Google Workspace is the identity provider (IdP). Every app that supports it uses SSO with Google.
- **Least privilege.** People get the access their role needs, nothing more. Extra access is time-limited.
- **Access follows the role, not the person.** Access is granted by role (OU + groups), so it changes automatically when someone joins, moves or leaves.
- **Every change has an owner and a record.** Requests and approvals live in the ticketing system.

## Requirements

| Control | Standard |
|---|---|
| 2-Step Verification | Enforced for everyone. Security keys required for admins. |
| SSO | Required for every app that supports SAML/OIDC. Apps without SSO are listed in the SaaS inventory with an owner. |
| Admin accounts | Separate admin account per admin, no daily work on it. Super admins: at least 2, at most 3. |
| Shared accounts | Not allowed. Where unavoidable, the credentials live in the password manager with a named owner. |
| Service accounts and API keys | Named owner, least-privilege scopes, stored in a vault, rotated every 12 months or when the owner leaves. |
| Session length | Google sessions re-authenticate at least every 14 days. Admin console every 12 hours. |
| Third-party OAuth apps | Unknown apps blocked by default. New apps approved by IT before they can read company data. |

## Joiner, mover, leaver

- **Joiner:** account created from the HR record before day one. Role groups and license assigned automatically. Temporary password handed over in person, changed at first sign-in.
- **Mover:** role groups swapped on the effective date. Access granted outside the role is reviewed, not silently kept.
- **Leaver:** access removed at the cutoff time (see the [Offboarding runbook](../runbooks/02-offboarding.md)). Accounts are suspended, never deleted, until the retention period ends.

## Requesting access

1. Open a ticket: what system, what level (view / edit / admin), why, and until when.
2. Approvals:
   - **Standard access in your role:** manager.
   - **Sensitive data (finance, HR, customer, production):** manager + data owner.
   - **Admin rights or API keys:** manager + system owner + Security.
3. IT grants the access, notes the expiry date, and closes the ticket.

## Access reviews

Every quarter, each system owner confirms who has access to their system. IT removes anything that isn't confirmed within 10 business days. Admin and super-admin lists are reviewed every month.
