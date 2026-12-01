# Runbook: Employee Offboarding

**Trigger:** HR submits the exit in the HRIS or the offboarding form. **Never** act on a forwarded email, a DM, or a request from the employee themselves.
**Goal:** all access closed at the cutoff, data kept, devices back, nothing broken in production.
**Automation:** see the [Workspace JML Kit](https://github.com/yaronwainberg/workspace-jml-kit) (Google Workspace) and the [AI Offboarding Agent](https://github.com/yaronwainberg/ai-it-ops-agents) (full multi-system flow).

## Set the cutoff

| Exit type | Cutoff |
|---|---|
| Voluntary | 18:00 on the last working day, in the **employee's** time zone |
| Involuntary | Immediately when HR confirms the meeting has started. No messages to the employee before that. |
| Last day already passed | Immediately |

## Before the last day

- [ ] Verify exactly one account matches (check by employee ID, not name)
- [ ] Inventory: groups, Drive and shared drives, apps (SSO and own-login), API keys, devices, shared password-manager items, admin roles, **automations running under the user** (Apps Script, Zapier/n8n, scheduled jobs)
- [ ] Ask the manager who receives the data (default: the manager)
- [ ] **Admin roles handed over** to another admin
- [ ] **Automations re-owned**, so nothing breaks when the account is suspended
- [ ] Remote employee: send the device return kit, return deadline last day + 7

## At the cutoff (in this order)

1. [ ] Google Workspace: reset password, **sign out of all sessions**, revoke OAuth tokens and app passwords, invalidate backup codes
2. [ ] Suspend the account, move it to the Offboarded OU, remove from groups (save the list first)
3. [ ] Set the approved auto-reply. Remove any mail forwarding.
4. [ ] Suspend the user in MDM / device directory and the zero-trust / VPN tool
5. [ ] Deactivate Slack. Transfer channel ownership.
6. [ ] Own-login apps: remove the user in each one (from the SaaS inventory)
7. [ ] AI tools: remove seats, revoke API keys the user created
8. [ ] Lock the password-manager account and transfer the vault (with approval)

## After the cutoff

- [ ] Transfer Drive and Calendar to the data owner. Keep the mailbox per retention (Vault).
- [ ] **Rotate every shared credential** the person could access, within 48 hours (immediately if involuntary)
- [ ] Release licenses
- [ ] Device returned: check condition and serial, then wipe through MDM and mark it "ready for reuse"
- [ ] Device not returned by day 7: MDM lock, notify the manager and HR. Day 14: decide on a remote wipe, mark the asset lost.
- [ ] Day 30 (or after legal hold ends): decide on account deletion. **Suspend, never delete, before that.**

## Legal hold

If HR or Legal flags a legal hold: preserve everything. No transfer, no deletion and no wipe until Legal releases it.
