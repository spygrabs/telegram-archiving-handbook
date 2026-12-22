# What SpyGrabs can access and how to revoke it

[Contents](../README.md) · [Русский](../ru/04-security-and-privacy.md) · SpyGrabs team · 22 December 2026 UTC

A post link, a group invitation and a signed-in Telegram account expose different information. Find out who can read the source and who can publish at the destination. If the access required goes beyond what you can share, use a [local export](01-telegram-export-limits.md).

**Never share a Telegram login code or two-step verification password with any person in direct messages.** SpyGrabs support will never ask for credentials in chat. Before confirming any sign-in, always verify the exact official bot handle [@spygrabsplus_bot](https://t.me/spygrabsplus_bot) against the [contact directory](https://spygrabs.pro/seller-details.html). If you prefer not to link your primary account, use an invite link or a secondary Telegram account. See [Telegram's account guidance](https://telegram.org/faq).

## Who can see the material

| What you share | What it can expose | What to check first |
| --- | --- | --- |
| A public post link | The service receives the link and information about your interaction with the bot. Reading a public post usually requires no login to your account. | Permission to share the content with a third party and any personal data it contains |
| A private invitation | A separate service account may join the source. Administrators may see the new member. The account may be able to read other posts. | Owner approval to share the invitation and admit a new member, and who will remove it afterwards |
| A session on your Telegram account | A signed-in session may access cloud chats and media and act on your behalf beyond the selected post. No separate member needs to join the source. | Whether you trust the service with that access and know how to end it |
| Permission to create a channel or post in a group | Publishing requires separate permissions. Existing members and administrators may see the material. | Ownership, membership, active invitations and any linked discussion groups |

[Section 2.5 of the SpyGrabs agreement](https://spygrabs.pro/terms.html#services) describes an invitation that allows the service account to join without approval. If the group requires an administrator to approve the request, this option does not apply. Keep the group settings intact and invitations private when asking for a quote.

## What confirming sign-in ("Link Device") means

Approving sign-in via Telegram's "Link Device" screen (QR code or standard sign-in flow in the verified official bot) creates a [new Telegram session](https://core.telegram.org/api/qr-login), similar to Telegram Web. It operates on [Telegram cloud data](https://telegram.org/privacy). Files stored locally on your phone, your device photo library and other apps are **not** accessible to that session.

Under [section 3.2 of the SpyGrabs Privacy Policy](https://spygrabs.pro/privacy-policy.html#purposes), the service commits to using the session **strictly for operations requested by the user**. You keep full control: you can use a secondary account and terminate the session anytime in **Settings → Devices** as soon as your task finishes. Decline any unfamiliar sign-in requests.

## How to revoke access

1. **Session.** On a trusted device, go to **Settings → Devices** in Telegram. Select the session, terminate it and check that it disappears. [During the first 24 hours after a new login](https://core.telegram.org/method/account.resetAuthorization) you may need a device that was already signed in. This can interrupt unfinished work.
2. **Invitation.** Ask the administrator to [revoke the link](https://core.telegram.org/api/invites). Check the member list and separately remove any service account that joined. Ask support to confirm that the account has left and processing has stopped.
3. **Destination.** Review posting rights, remove temporary administrators and revoke unused invitations. Check which messages have already gone out and who could read them.

If you suspect an unauthorized login, act immediately even if a job is still running. See the [incident guide](../SECURITY.md).

## Data retention and deletion

When you interact with a bot, [Telegram can share profile data with the developer](https://telegram.org/privacy). The [English site notice](https://spygrabs.pro/en/privacy-policy.html) is a short website summary. The [full Russian privacy policy dated 16 October 2026](https://spygrabs.pro/privacy-policy.html) covers the bot and website. Sections 2–6 describe the following data.

- Bot interactions may include your Telegram ID, name, username, language, submitted links, jobs, usage limits and support messages. Linking your account adds a Telegram session.
- Order records may include the plan, amount, payment ID and status. The service says the payment provider handles full card details.
- The website may collect IP addresses, browser and device data, cookies, campaign tags and analytics identifiers. Section 4 lists Telegram, payment and analytics providers, hosting and the grounds for sharing data.

Under [section 5.3](https://spygrabs.pro/privacy-policy.html#storage), the website normally keeps files prepared on the site for **about 30 minutes**. The policy sets no such deadline for sessions, job history or copies delivered to chats. Ask about the retention period for each category you care about.

Ending a session stops further access through it. To request deletion of service data, [contact support privately](https://spygrabs.pro/seller-details.html) with the data category and approximate date. If you linked your account, explicitly request deletion of the stored session. You can also ask for information, request corrections or withdraw consent. Ask what was deleted and which records must be retained by law, such as some payment records.

Check the bot chat, destination group, local folder and synced copies separately. The service does not control every copy held by recipients.

---

[← Previous](03-forums-and-channel-migration.md) · [Contents](../README.md) · [Next →](05-pricing-and-policies.md)
