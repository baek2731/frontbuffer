---
layout: single
title: 'Samsung Health Not Syncing: Last Synced Date and Fixes'
date: 2026-10-19 14:18:00 +0000
last_modified_at: 2026-12-04 00:00:00 +0000
categories: [tech]
tags: ["guide", "samsung", "health", "syncing", "fixes"]
excerpt: 'Samsung Health not syncing? Fix old "Last synced" dates, missing data, or app issues. Troubleshoot Samsung account, Health Connect, and watch sync'
header:
  image: https://images.frontbuffer.net/posts/samsung-health-not-syncing-last-synced-date-and-fixes/og.png
  overlay_filter: 0
author_profile: false
read_time: true
share: true
---

If Samsung Health shows an old "Last synced" date, or your data is missing on a new phone or in another app, first work out which sync is failing. Samsung Health has two separate ones: a sync with your Samsung account that backs data up and restores it on other devices, and a sync with Health Connect that shares data with other apps on the same phone. A watch also feeds the phone separately. The fixes differ for each, and most of the steps below come from Samsung support pages and from replies by Samsung staff on Samsung's community forums.

*Checked October 16, 2026. Samsung's menu labels have changed over time and differ by region. On December 4, 2026 we also read menus on one Galaxy S24 Ultra; see the section on that phone below. We did not re-open the sources listed at the end on that date.*

## Which sync is broken

| Sync | What it does | Where to look |
|---|---|---|
| Samsung account sync | Backs up and restores data between devices through your Samsung account | Samsung's Canada page says Menu, Settings, then **Sync with Samsung account**. Samsung staff replies mention Settings, then **Accounts**, then **Auto Sync**. Other pages call it **Sync with Samsung Cloud** |
| Health Connect sync | Shares data between Samsung Health and other apps on the phone | Samsung Health, Settings, **Health Connect**, **Data and access**, per [Samsung Developers](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect) |
| Watch to phone | Moves watch data to the phone app | Check the network and app updates, per [Samsung's US troubleshooting page](https://www.samsung.com/us/support/troubleshooting/TSG01003270). If the watch was set up without a phone, its recent activity is stored only on the watch |

## Fix the Samsung account sync

Work through these in order.

1. **Check the switch and press Sync now.** [Samsung's Canada support page](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sync-your-data-in-samsung-health/), updated November 2024, says syncing backs up and restores your data through your Samsung account. It describes turning the sync on, an optional **Sync only on Wi-Fi** switch, and a **Sync now** option in the menu. If the Wi-Fi-only switch is on, sync waits for Wi-Fi.
2. **Turn sync off, restart the phone, turn it back on.** A Samsung community moderator gave this advice to a user whose [Last synced date showed December 31, 1969](https://us.community.samsung.com/t5/Samsung-Apps-and-Services/samsung-health-app-stays-synced-at-1-jan1970/td-p/2738985).
3. **Clear the app's cache.** Samsung staff on Samsung Members suggest Settings, Apps, Samsung Health, Force stop, then Storage and Clear cache. Do not choose Clear data. See the warning below.
4. **Update the app and the phone.** The same [Samsung Members reply](https://r2.community.samsung.com/t5/Galaxy-S/Now-Bar-Samsung-Heath-Issues/m-p/23069943) lists a software update and the latest Samsung Health version.
5. **Check the privacy consent after an update.** One user on Samsung's EU community reported that after Samsung Health 7.00.0.107, sync failed with "Couldn't sync, go to settings" and the sync page kept loading. The fix was turning **Consent to the processing of health and wellness data** back on under [Settings, Privacy](https://eu.community.samsung.com/t5/health-club/samsung-health-not-syncing/td-p/14958220). That is one user's report, not a Samsung statement.
6. **Send an error report if it still fails.** Samsung staff ask for a screenshot of the error and the app's logs, available under Settings, Error reports.

## Fix the Health Connect sync

- **Open Settings, Health Connect, Data and access** in Samsung Health and confirm the data types you want are turned on.
- **Check Sync with Samsung Cloud.** Samsung Developers lists it as part of the sync settings. One developer on Samsung's US community reported that Samsung Health [was not writing to Health Connect until Sync with Samsung Cloud was turned on](https://us.community.samsung.com/t5/Samsung-Apps-and-Services/Samsung-Health-Not-Writing-to-Health-Connect/td-p/3358964), again a single user's report.
- **A newly connected app sees only about 30 days of history by default,** according to [Android's documentation](https://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data). That is how Health Connect works, not a sync failure.
- **Google Fit is a separate system.** If you also use Google Fit, our explainer [Google Fit vs Health Connect: Are They the Same?](https://frontbuffer.net/tech/google-fit-vs-health-connect-are-they-the-same/) covers what is ending and what is not.

## What we saw on a Galaxy S24 Ultra

On December 4, 2026 we read the menus below on one Galaxy S24 Ultra (model SM-S928N) running One UI 9.0. The phone showed Samsung Health version 7.1.4.003. The English names in the table are our own translations of the labels we read. Samsung's English names may differ. This section lists labels we read on the screen. It does not report the result of a sync, a cache clear or a reset.

| Where we looked | What the phone showed | How it compares with the steps above |
|---|---|---|
| Samsung Health Settings, Samsung Cloud sync | The screen has two entries: Sync now and Sync options. Sync options offers two choices: Wi-Fi only and Wi-Fi or mobile data. The screen text says syncing happens only on Wi-Fi when the Wi-Fi option is selected | The Canada page describes a **Sync only on Wi-Fi** switch. Our phone words the same idea as a choice between two options, so match the setting by meaning, not by name. The entry name is closest to the "Sync with Samsung Cloud" label mentioned above |
| Settings, Apps, Samsung Health | An app info screen that shows the app version, and buttons at the bottom that include Open, Delete and Force stop | Samsung Members staff name Force stop in the cache steps. On our phone it is a button at the bottom of the app info screen |
| Storage screen inside that app info | Four rows: Application, Data, Cache and Total. Two buttons: Clear data and Clear cache | This matches the cache steps above. Clear data is on the same screen as Clear cache, so read the label before you tap |
| Samsung Health Settings, Connected apps and services, Health Connect | The data and access screen lists Distance, Steps, Activity and Calories burned | Samsung Developers describe Settings, Health Connect, Data and access. On our phone Health Connect sits one level down, under Connected apps and services |
| Error reports | We did not find a menu named Error reports. We did find a Contact us button with a Send question or error option | Step 6 above names Settings, Error reports, from Samsung staff replies. On our phone the closest label we found was the contact option, which is our reading and not a Samsung statement |

Our reading, not a Samsung statement: the labels differ from the support pages in small ways, but each step above has a matching screen on our phone, except Error reports, which we could not find by that name. Samsung's pages are dated, and the Canada page was updated in November 2024, so menus may have moved between app versions. Other models, regions and app versions may differ.

What we could not confirm on the phone:

- What Sync now does or how long it takes. We are not reporting a sync result.
- Where the Last synced date appears on the screens we read.
- What changing Sync options does to existing data.
- Where the Contact us button sits inside the app, and what the error option sends.
- Samsung's own English names for the labels we read.

## Do not reset the app to fix sync

One user on Samsung's US community reset Samsung Health after sync stopped, which cleared their statistics. The app then showed "No synced data," and the data came back only after it resynced, according to the [thread](https://us.community.samsung.com/t5/Galaxy-S21/Samsung-Health-not-syncing-for-days/td-p/3367951). The accepted answer in that thread says a resync after a reset may take time, and that you should be signed in with the correct Samsung account and have a stable connection.

Because a reset can erase local data, download a copy first. Our guide on [backing up Samsung Health data](https://frontbuffer.net/tech/how-to-backup-samsung-health-data-before-account-deletion/) covers the download and the Samsung Cloud backup. For how Samsung Health and Health Connect fit together, see [Samsung Health vs Google Health Connect](https://frontbuffer.net/tech/samsung-health-vs-google-health-connect-feature-comparison/).

## If nothing works

Contact Samsung Support with the error message and the log file from Settings, Error reports. Samsung's pages checked for this article do not list a fix beyond these steps.

## Update log

- December 4, 2026: added the section on a Galaxy S24 Ultra. The steps and sources above were not changed.

---
Sources:
- [Sync your data in Samsung Health on your Galaxy phone, Samsung Canada Support](https://www.samsung.com/ca/support/mobile-devices/galaxy-phone-sync-your-data-in-samsung-health/)
- [Samsung Health data does not sync, Samsung US Support](https://www.samsung.com/us/support/troubleshooting/TSG01003270)
- [Accessing Samsung Health Data through Health Connect, Samsung Developers](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect)
- [Samsung Health Last Synced Date, Samsung Community](https://us.community.samsung.com/t5/Samsung-Apps-and-Services/samsung-health-app-stays-synced-at-1-jan1970/td-p/2738985)
- [Now Bar Samsung Heath Issues, Samsung Members](https://r2.community.samsung.com/t5/Galaxy-S/Now-Bar-Samsung-Heath-Issues/m-p/23069943)
- [Samsung Health not syncing, Samsung Community (EU)](https://eu.community.samsung.com/t5/health-club/samsung-health-not-syncing/td-p/14958220)
- [Samsung Health Not Writing to Health Connect, Samsung Community](https://us.community.samsung.com/t5/Samsung-Apps-and-Services/Samsung-Health-Not-Writing-to-Health-Connect/td-p/3358964)
- [Samsung Health not syncing for days, Samsung Community](https://us.community.samsung.com/t5/Galaxy-S21/Samsung-Health-not-syncing-for-days/td-p/3367951)
- [Read raw data, Android Developers](https://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data)
