# Test a Telegram forum migration with two topics

[Contents](README.md) · [Русский](MIGRATION-TEST.ru.md) · SpyGrabs team · 22 December 2026 UTC

Six test posts let you independently verify how any export or migration tool (Telegram Desktop, SpyGrabs, etc.) preserves topic separation, message order, captions, albums and reply relationships before running a full migration.

[CSV worksheet](examples/checks.csv) · [Circle 1](examples/A2-1-circle.png) · [Square 2](examples/A2-2-square.png) · [Document B2](examples/B2-check.pdf)

## Set up

Create a private test group you own with topics enabled. Keep work chats, personal photos and client data out of the test. Create two topics named `A · Theory` and `B · Practice`. Exclude service notices, the General topic and topic creation messages from your counts.

Download the three files above and keep the originals. Record the date and time zone, platform, client name and version, method, range, filters and expected cost. Review [access](en/04-security-and-privacy.md) and [pricing](en/05-pricing-and-policies.md) before running anything. Even a small test may incur a charge.

## Create the sample

Post in the order below, alternating topics. The labels let you compare results even if the copy has different message IDs.

| Step | Topic | Action |
| --- | --- | --- |
| 1 | A | Post `A1 · План / Plan` |
| 2 | B | Post `B1 · FAQ https://telegram.org/faq`, disable the link preview and add one reaction to this message |
| 3 | A | Send the [circle](examples/A2-1-circle.png) and [square](examples/A2-2-square.png) as two photos in one album, in that order. Use the shared caption `A2 · Ёжик / café` |
| 4 | B | Attach [B2-check.pdf](examples/B2-check.pdf) as a document with the caption `B2 · PDF` |
| 5 | A | Use Reply on A1 and send `A3 · Ответ / Reply` |
| 6 | B | Type `B3 · Ссылка / Link` and append the link copied from B1 in the test group to the same message. Keep this link out of your report |

**Reference counts** are 2 topics, 6 posts, 1 album and 3 attachments. Count the album as one post with two attachments. The document is the third attachment. Your client's message count may differ. Exclude reactions and links from attachment counts.

## Compare results

1. Check the source topics. Expect A1 → A2 → A3 in the first and B1 → B2 → B3 in the second. Record original times and visible authors privately.
2. If [Telegram Desktop export](en/01-telegram-export-limits.md) is available, include photos and documents and keep the folder. For export to the bot chat and [migration to a test group](en/03-forums-and-channel-migration.md), select each topic separately with all content types included. Run only the modes you need and are authorized to use.
3. Use one column per method in your own copy of the [worksheet](examples/checks.csv). Record “match”, “partial”, “missing”, “not applicable” or “not tested” along with the observation. The columns `desktop`, `bot_chat` and `migration` refer to local export, the bot conversation and migration respectively.
4. Open the album. Verify the order and caption characters. Telegram may resize images sent as photos. For the PDF check for one page, the marker `B2-047`, the number `12,50` and an original size of **72,970 bytes**. If byte-for-byte accuracy matters, compare the two files directly. Matching sizes alone are insufficient.
5. Check whether A3 still replies to A1 and whether the B3 link opens the source or the copy. Record the reaction, authors and original timestamps. Check the web address in B1 without expecting the external site to open offline.
6. Disconnect from the network and open all three attachments in the local export. For the destination group, review roles and members. Repeat a range only in the test group if you accept any associated terms and charges. Record duplicates and actual cost.
7. After testing, [end unused sessions](en/04-security-and-privacy.md#how-to-revoke-access), revoke invitations and check membership. Remove unnecessary test copies when you finish comparing.

## Describe a partial result

Fictional example. All six labels and three attachments appear in the destination. A2 arrived as two separate photos and B3 opens the original group. The attachment count matches. Album grouping was lost and the link still depends on access to the source.

A useful report includes client version, date, mode, labels and observations. Omit private chat addresses, participant names, source links and payment details from [public contributions](CONTRIBUTING.md).

---

[Contents](README.md)
