---
layout: single
title: 'Which Galaxy AI Features Work Offline on a Galaxy S24 Ultra'
date: 2026-12-04 14:39:00 +0000
categories: [tech]
tags: ["explainer", "samsung", "galaxy ai", "offline"]
excerpt: 'We tried Interpreter, Transcript Assist and Writing Assist in airplane mode on a Galaxy S24 Ultra and compared them with Samsung''s offline list.'
header:
  image: https://images.frontbuffer.net/posts/which-galaxy-ai-features-work-offline-on-a-galaxy-s24-ultra/og.png
  overlay_filter: 0
author_profile: false
read_time: true
share: true
---

We tried three Galaxy AI features in airplane mode on a Galaxy S24 Ultra running One UI 9.0 and compared the results with what Samsung's older support pages say. Interpreter and Transcript Assist worked offline. Writing Assist did not show its options, and Samsung's "Process data only on device" switch changed nothing we could see.

*Checked December 3, 2026 against Samsung's UK support page for the S24 series (last updated April 29, 2024) and Samsung's Knox Journals post of June 12, 2024, and by trying three features on one Galaxy S24 Ultra (Korean model SM-S928N) in airplane mode. We tested only those three features.*

## How we tested

We turned on airplane mode and used each feature with a short, harmless test sentence. We did not record the Wi-Fi state separately from airplane mode. The phone was signed in to a Samsung Account, and the language packs for Interpreter were already installed. Samsung's pages are from 2024 and describe older software, so they are a reference point and not a promise about One UI 9.

## Samsung's table against what we saw

| Feature | What Samsung's 2024 page says | What we saw in airplane mode |
|---|---|---|
| Interpreter | Listed as working offline | It worked. It showed the Korean sentence we spoke. To see another language we had to choose it from the tabs at the top, which listed only the language packs installed on the phone. It did not show several languages at once |
| Transcript Assist (text conversion in the voice recorder) | Listed as working offline | The conversion worked |
| Writing Assist, Style and grammar | Works offline and online. A footnote says you may have to turn on "Process data only on device" | The Writing Assist options did not appear. The on-device option was not active for it in our test |
| Auto format, Correct spelling, Generate cover, summaries, generative editing | Online only | Not tested |

Samsung's September 2026 One UI 9 post adds that Interpreter needs a Samsung Account login and that some languages need a language pack download. That matches what we needed: a signed-in account and installed packs. We did not test Interpreter signed out or without a pack.

## The "Process data only on device" switch

Samsung's June 2024 Knox post gives the path Settings, then Advanced features, then Advanced intelligence. On our One UI 9.0 phone the setting is at the bottom of Settings, then Galaxy AI (the screen's subtitle is "Advanced intelligence" in Korean). We switched it on and saw no pop-up, and no item in the Galaxy AI list changed. Samsung's Knox post says some Galaxy AI features need cloud processing and that this setting lets you decide whether to allow online processing, but it does not say what changes when the setting is on. Our test did not show that either.

## Our reading

This is our reading of one phone and three features. If you expect to use Galaxy AI without a connection, Interpreter and voice-recorder text conversion are the two we saw work. Install the language packs you need while you are online, because Interpreter only offered the packs already on the phone. Writing Assist looks like a feature to count on only when you have a connection, but we could not confirm why its options were missing.

## What we could not confirm

- Whether Wi-Fi or mobile data was off separately from airplane mode during the test.
- Why Writing Assist did not show its options offline, and whether switching on "Process data only on device" would bring them back. The setting was not active for Writing Assist in our test.
- What "Process data only on device" actually changes. Neither Samsung's pages nor our test showed it.
- Whether Interpreter produced the translated line offline, since we recorded the spoken sentence and the tab choice and did not log the translated text separately.
- How these features behave on other models, other regions, signed out of a Samsung Account, or without language packs.
- Any feature we did not try, including the ones Samsung lists as online only.

---
Sources:
- [How to use the Galaxy AI features on the S24 series, Samsung UK Support](https://www.samsung.com/uk/support/mobile-devices/how-to-use-the-galaxy-ai-features-on-the-s24-series/)
- [The Knox Journals: Stay in Control of Your Security, Samsung Newsroom Singapore](https://news.samsung.com/sg/the-knox-journals-stay-in-control-of-your-security-your-data-used-exactly-how-you-see-fit)
- [Samsung Begins Official Rollout of One UI 9, Samsung Newsroom](https://news.samsung.com/global/samsung-begins-official-rollout-of-one-ui-9-bringing-the-latest-galaxy-experiences-to-more-devices)

