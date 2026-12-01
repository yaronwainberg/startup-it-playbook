# Device & Endpoint Security Policy

**Applies to:** every laptop, desktop and phone that accesses [Company] data
**Owner:** IT · **Review:** every 12 months · **Version:** 1.0

## Company devices

Every company device is enrolled in MDM before it's handed over (zero-touch through Apple Business Manager / Windows Autopilot where possible) and must meet this baseline:

| Control | Standard |
|---|---|
| Disk encryption | FileVault (macOS) / BitLocker (Windows) on, recovery keys escrowed in MDM |
| Endpoint protection | EDR agent installed, running and reporting |
| OS updates | Security updates installed within 14 days, critical ones within 72 hours |
| Screen lock | Locks after 5 minutes, password or biometrics required |
| Local admin | Users are not local admins by default. Temporary elevation by request. |
| Firewall | On |
| Remote actions | Lock and wipe enabled in MDM |

Devices that fall out of compliance get a warning. After 7 days they lose access to company apps until they're fixed.

## Personal devices (BYOD)

- **Phones:** allowed for email, chat and calendar through the managed work profile or app protection. A screen lock and an up-to-date OS are required.
- **Personal computers:** not allowed for company data unless IT approves it, with a browser-only or virtual-desktop setup.
- IT can remove the **work profile and company data** from a personal device. IT will never fully wipe a personal device.

## Remote and traveling staff

- Use the company zero-trust / VPN client for internal resources. Don't work on sensitive data over untrusted public Wi-Fi without it.
- Keep devices with you while traveling. Never check laptops into airline luggage.

## Lost or stolen device

Report it to IT **immediately**, day or night. See the [Lost or stolen device runbook](../runbooks/04-lost-or-stolen-device.md).

## End of life

Devices are wiped through MDM, checked and logged in the asset inventory before they're reused, sold or recycled. Drives that can't be wiped are physically destroyed by a certified vendor.
