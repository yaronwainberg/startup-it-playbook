# Building IT From Scratch: The First 90 Days

A practical plan for the first IT hire at a startup of roughly 30-150 people, with a remote or hybrid team spread across countries. It's based on building IT operations from zero for a 100+ person company split between the US and Israel.

The order matters: **identity first, then devices, then process, then automation.** Every later step depends on the one before.

---

## Days 1-30: See everything, close the biggest holes

**Goal:** know what exists, and stop the things that could hurt the company this month.

### Discover
- [ ] List every person with an account (from Google Workspace / the HRIS) and compare it with the payroll list. **Former employees with active accounts are the #1 finding.**
- [ ] SaaS inventory: every app the company pays for or uses, with owner, cost, SSO yes/no and number of seats. Start from finance card statements and Google OAuth grants.
- [ ] Device inventory: who has what, OS, encrypted or not, managed or not
- [ ] Admins: who has super admin or admin in every important system
- [ ] Where shared passwords live today (be ready for spreadsheets and Slack messages)

### Fix fast
- [ ] Suspend accounts of people who already left
- [ ] **Enforce 2-Step Verification** for everyone (give people a 7-day enrollment window)
- [ ] Cut super admins down to 2-3, with separate admin accounts and security keys
- [ ] Roll out the **password manager** and move shared credentials into it. Rotate the ones that were in docs or chat.
- [ ] Block unknown third-party OAuth apps from reading company data
- [ ] Turn off "anyone with the link" sharing for sensitive shared drives
- [ ] Set up a basic **ticketing channel** (helpdesk tool or at least a dedicated Slack channel) so requests stop arriving as DMs

**Day-30 deliverable:** a one-page risk report for management. What we found, what's fixed, what's next.

---

## Days 31-60: Build the foundation

**Goal:** every person and every device is managed in a standard way.

### Identity
- [ ] Organize Google Workspace: OUs by department/role, groups for access, naming standards
- [ ] Connect the main apps to **SSO** (Slack, the CRM, project tools, AI tools)
- [ ] Define role-based access: which groups and apps each role gets

### Devices
- [ ] Choose and deploy **MDM** (Jamf / Kandji / JumpCloud / Intune depending on the fleet). Zero-touch enrollment for new devices.
- [ ] Enforce the baseline: encryption, screen lock, OS updates, firewall
- [ ] Deploy **EDR** to every device, with alerts going to the ticketing system
- [ ] Remote access: a **zero-trust** tool (e.g. Tailscale or Cloudflare Access) instead of shared VPN credentials

### Security basics
- [ ] DNS filtering / DDoS protection for the company domains (e.g. Cloudflare)
- [ ] Email security: SPF, DKIM, DMARC on all sending domains
- [ ] Security awareness training for everyone, including a phishing simulation

**Day-60 deliverable:** 100% of devices managed and encrypted, the core apps behind SSO, and a working ticketing system with SLAs.

---

## Days 61-90: Process, policy, automation

**Goal:** IT runs on documented processes, and the repetitive work runs itself.

### Policies (see [/policies](policies))
- [ ] Acceptable use · identity & access · devices · passwords & credentials · AI tools
- [ ] Every employee acknowledges them. New hires do it during onboarding.

### Runbooks (see [/runbooks](runbooks))
- [ ] Onboarding · offboarding · security incident · lost device
- [ ] Practice the incident runbook once (a 30-minute tabletop exercise)

### Automation
- [ ] **Joiner-mover-leaver automation** from the HR trigger ([example](https://github.com/yaronwainberg/workspace-jml-kit))
- [ ] Auto-categorize and auto-assign tickets, and auto-answer the common ones ([example](https://github.com/yaronwainberg/ai-it-ops-agents))
- [ ] License reclamation: a monthly report of inactive seats

### AI rollout
- [ ] Pick the approved AI tools, set up company workspaces with SSO and no training on company data
- [ ] Publish the [AI Tools policy](policies/05-ai-tools.md) and run a short training

**Day-90 deliverable:** documented policies and runbooks, automated onboarding and offboarding, an AI rollout with guardrails, and a 12-month IT roadmap with a budget.

---

## Metrics to report every month

| Metric | Target |
|---|---|
| Accounts with 2SV | 100% |
| Devices managed + encrypted | 100% |
| Apps behind SSO | Rising every month |
| Offboarding: access closed by the cutoff | 100% |
| Ticket first response within SLA | > 90% |
| Inactive paid seats | Falling every month |
| Open critical security findings | 0 |
