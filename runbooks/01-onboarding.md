# Runbook: Employee Onboarding

**Trigger:** HR marks a hire as signed in the HRIS, or submits the onboarding form.
**Goal:** the new hire is productive on day one, with exactly the access their role needs.
**Automation:** steps marked (A) can be automated, e.g. with the [Workspace JML Kit](https://github.com/yaronwainberg/workspace-jml-kit).

## Inputs needed from HR (at least 5 business days before start)

Full name · role · department · manager · start date · location and time zone · office or remote · employee or contractor · personal email (for shipping and day-one contact) · shipping address for remote hires

If anything is missing, ask HR before starting. Don't guess the role.

## T-5 business days

- [ ] (A) Create the Google account (first.last@domain) in the role's OU, with a temporary password and "change at next sign-in"
- [ ] (A) Assign license, baseline groups (all@) and role groups
- [ ] Assign a laptop from stock, or order one. Record the serial in the asset inventory against the user
- [ ] Enroll the laptop in MDM (zero-touch if possible), confirm encryption, EDR and baseline apps
- [ ] Remote hire: ship the laptop with tracking, and confirm delivery 2 days before the start date
- [ ] Create accounts in apps without SSO (from the SaaS inventory for the role)
- [ ] Add to the password manager and the role's shared folders

## T-1 day

- [ ] (A) Send the manager the welcome pack: email address, start time, and who hands over the temporary password
- [ ] Confirm the laptop checked in to MDM and is compliant
- [ ] Book a 30-minute IT welcome session

## Day 1 (IT welcome session)

- [ ] Hand over the temporary password by phone or in person, never by email or chat
- [ ] User signs in, sets a new password, enrolls **2-Step Verification** (authenticator or security key)
- [ ] Sign in to Slack, password manager and core apps through SSO
- [ ] Walk through: the [Acceptable Use](../policies/01-acceptable-use.md) and [AI Tools](../policies/05-ai-tools.md) policies, how to open an IT ticket, how to report phishing
- [ ] User acknowledges the policies (recorded in the HRIS or a form)

## Day 7 check

- [ ] Ask the user and manager: anything missing?
- [ ] Remove any access granted "just for the first week"
- [ ] Close the onboarding ticket with the checklist attached

## Contractors

Same flow, plus: an account expiry date set to the contract end date, no access to restricted data without the data owner's approval, and a personal-device setup only if approved (see the [Device policy](../policies/03-devices-and-endpoints.md)).
