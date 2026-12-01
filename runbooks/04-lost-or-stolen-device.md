# Runbook: Lost or Stolen Device

**Goal:** protect company data within the first hour, without wiping a device that might still turn up.

## What the employee does (put this in onboarding)

1. **Report it to IT immediately**, day or night, through [#it-help / IT phone number]. Don't wait to "look one more time".
2. If it was stolen, file a police report and send IT the report number.
3. Don't try to track or recover a stolen device yourself.

## What IT does

### Within 15 minutes

- [ ] Open a ticket (Security Incident, SEV2) and confirm which device it is from the asset inventory
- [ ] Check in MDM: last check-in time, encryption status, OS version
- [ ] **Sign the user out of all Google sessions** and revoke tokens, so the device loses access to company data
- [ ] Send the **MDM Lock / Lost Mode** command, with a message showing the IT contact number
- [ ] Phones: remove the work profile / company data

### Within 1 hour

- [ ] Reset the user's password and re-enroll 2SV on their new or loaner device
- [ ] Check sign-in logs since the device was last seen, for unusual activity
- [ ] Give the user a loaner device so they can keep working

### Decide on wipe

| Situation | Action |
|---|---|
| Device was encrypted and is locked | Wait up to 7 days for recovery |
| Device not encrypted, or it holds restricted data | **Remote wipe now** (with IT lead approval) |
| Confirmed stolen | Remote wipe after the police report is filed |
| Not recovered after 7 days | Remote wipe, mark the asset as lost |

Wiping is irreversible, so it always needs a second person to approve it.

### Close out

- [ ] Asset inventory: mark the device as lost/stolen with the date and police report number
- [ ] Remove the device from MDM and Apple Business Manager / Autopilot only after the wipe is confirmed or the device is written off
- [ ] Insurance claim if applicable
- [ ] Note in the ticket: was the device encrypted? (This decides whether it's a data-breach notification case. An encrypted device usually isn't one.)

## Personal devices (BYOD)

Remove the **work profile and company data only**. Never wipe a personal device.
