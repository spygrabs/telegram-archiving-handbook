# What 866 Telegram channel analyses found

[Contents](README.md) · [Русский](RESEARCH.ru.md) · SpyGrabs team · 22 December 2026 UTC

From 22 July to 30 August 2026, SpyGrabs found **697,078 items** across 866 completed channel analyses. Video accounted for 219,378 items (31.5%) and text for 152,060 (21.8%). A video-only filter would leave 477,700 items in other categories outside the selection. Check whether those include instructions or documents needed to understand a recording.

The figures come from [the SpyGrabs team's 30 August 2026 study in Russian](https://spygrabs.pro/articles/telegram-download-statistics-2026.html). SpyGrabs is a commercial service. This sample reflects what its users asked it to analyze.

## Sample composition

| Type | Items | Share |
| --- | ---: | ---: |
| Photos | 304,242 | 43.6% |
| Video | 219,378 | 31.5% |
| Text | 152,060 | 21.8% |
| Audio, including voice messages | 10,857 | 1.6% |
| Documents | 10,541 | 1.5% |
| **Total** | **697,078** | **100.0%** |

[Download the aggregate CSV](data/channel-items-2026-08-30.csv). The `category` field identifies the type, `items` is the count and `percent` is its share as a percentage. The CSV uses a decimal point. The file omits the total row so that summing the column counts every item once.

## Check the calculation

1. Sum the five values in `items` to get 697,078.
2. Divide each category count by that total, multiply by 100 and round to one decimal place. For video, `219378 / 697078 × 100 ≈ 31.5%`.
3. Subtract 219,378 from 697,078 to get 477,700 items in other categories, or 68.5%. This is a share by item count. The share by file size may differ.
4. The mean number of items per analysis is `697078 / 866 ≈ 804.94`. Computing a median would require the individual sample sizes.

## What the numbers can tell us

The unit of observation is a completed analysis. A source could have been analyzed more than once. The published figures cannot establish the number of distinct channels, posts or files. An item found during analysis may never have been exported.

Every detected item contributes equally, so larger channels carry more weight. The sample cannot describe a typical Telegram channel or Telegram users as a whole. It does not measure migration accuracy or a job success rate.

The source article separately reports 865,103 download events from 14 July 2025 to 30 August 2026. This measure uses a different period and unit. [The count of people who started the bot](PROJECT-FACTS.md) is separate too.

## Applying the result

Before [choosing a filter](en/03-forums-and-channel-migration.md), find one video with instructions in a separate message and one with a document. Check that both pairs still make sense after export. To check structure, try the [forum test](MIGRATION-TEST.md).

### Suggested citation

SpyGrabs. [Composition of 697,078 items across 866 channel analyses](https://spygrabs.pro/articles/telegram-download-statistics-2026.html). Observation period from 22 July to 30 August 2026. First-party service data, recalculated from five published categories.

---

[Contents](README.md)
