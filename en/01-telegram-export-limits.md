# How to export a Telegram chat to your computer and check the backup

[Contents](../README.md) · [Русский](../ru/01-telegram-export-limits.md) · SpyGrabs team · 22 December 2026 UTC

[Telegram Desktop](https://desktop.telegram.org/) can export available chat history to a local folder for free. Choose HTML to read it in a browser or JSON to process it with software. In either case, select the attachments you need. See [Telegram's guide to export formats](https://telegram.org/blog/export-and-more).

## Export one chat or several

1. Confirm that you have permission to make a copy. Pick a folder with enough free space. Check who can open it and whether it syncs to a cloud account.
2. For one chat or channel, open **⋯ → Export chat history**. For several chats, go to **Settings → Advanced → Export Telegram data**. [Menu locations](https://bugs.telegram.org/c/60/3) can vary by version.
3. Review the available dates, attachment types and maximum file size. Start with a short sample containing text and the media types you care about. If Telegram asks you to confirm the export, follow the prompt in your own app.
4. Start the export and let it finish. Keep the entire folder together. Moving the history file alone can break its links to local attachments.

If you cannot find the command, check that you are using Telegram Desktop. An owner can [restrict saving](https://telegram.org/blog/protected-content-delete-by-date-and-more). If so, ask the owner for an authorized copy.

## Check the archive offline

- Compare the dates of the first and last posts you need with the originals. Pick a post in the middle and note which attachments it contains.
- Disconnect from the internet. Open the HTML in a browser or the JSON in a local viewer. Check the beginning, middle and end of the history. Keep private exports out of online viewers.
- Open a file of each important type from the folder. Seek to the end of a video. Check photo captions and the page count of a document.
- If something is missing, review size limits, dates and file types. Record omissions. A spot check can miss errors. For a completeness check, reconcile every expected post.

A link in a message still depends on the external website. An offline folder alone cannot guarantee restoration of a channel, its members or its topics. Use the [migration test](../MIGRATION-TEST.md) to assess that separately.

## Keeping files on a phone

Watching a video in Telegram can put it in the [app cache](https://telegram.org/blog/cache-and-stickers). After clearing the cache you can download the file again while it is still in the cloud and you still have access. To keep a separate copy, use a permitted save action.

On iPhone, look for “Save Video”. If Photos cannot handle the format, try “Save to Files” and select a local folder. On Android, check the file menu for available save options and open the result in a file manager. On either device, check the saved copy offline. See the [iPhone guide in Russian](https://spygrabs.pro/articles/how-to-download-on-iphone.html).

## What the 2 GB and 4 GB limits mean

[Telegram lists](https://telegram.org/blog/700-million-and-premium) a 2 GB upload limit per file for regular accounts and 4 GB for senders with Telegram Premium. These are upload limits. Check export settings, free storage and third-party service limits separately.

[SpyGrabs says](https://spygrabs.pro/en/#faq) large videos may arrive in parts in the bot chat. If you need a single unchanged file, confirm the specific size and format before you start. Check the number of parts, duration and playback.

---

[Contents](../README.md) · [Next →](02-backup-methods-comparison.md)
