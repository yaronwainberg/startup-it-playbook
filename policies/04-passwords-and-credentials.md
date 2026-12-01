# Password & Credential Policy

**Applies to:** everyone at [Company]
**Owner:** IT · **Review:** every 12 months · **Version:** 1.0

## Passwords

- Use the **company password manager** for every work password. It generates and fills them for you.
- Your Google password is at least **14 characters** and isn't used anywhere else. A passphrase of 4 random words works well.
- Don't change passwords on a schedule. Change them **only if there's a reason** to think they were exposed.
- Never share your personal password with anyone, including IT. **IT will never ask for it.**

## Shared credentials

Some systems only allow one login. For those:

1. The credential lives in a **shared folder in the password manager**, never in a doc, sheet or chat.
2. Every shared item has a **named owner**.
3. Access to the folder is granted by role and reviewed every quarter.
4. When someone with access leaves, the owner **rotates the credential within 48 hours** (immediately if the exit is involuntary).
5. If the shared login uses 2FA, the 2FA seed is stored in the password manager too, and it's re-enrolled when someone with access leaves.

## API keys, tokens and secrets

- Created under a **company account or service account**, never a personal one.
- Stored in the password manager or a secrets vault. **Never** in code, tickets, docs or chat.
- Every key has an owner, a purpose and a spending or permission limit where the provider supports one.
- Rotated every 12 months, and immediately if exposed.

## If a secret is exposed

If you paste a password or key somewhere it shouldn't be (a ticket, a Slack channel, a repo):

1. Tell IT right away. Don't just delete the message.
2. The owner rotates the secret.
3. IT checks the logs for any use of the exposed secret.

## Recovery and resets

Password and 2SV resets require **identity verification**: a video call with camera on, or confirmation from the person's manager through a separate channel. Attackers often pretend to be locked-out employees.
