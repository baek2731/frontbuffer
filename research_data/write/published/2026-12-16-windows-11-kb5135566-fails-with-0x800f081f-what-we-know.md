---
layout: single
title: 'Windows 11 KB5135566 Fails With 0x800f081f: What We Know'
date: 2026-12-16 14:20:00 +0000
categories: [tech]
tags: ["explainer", "windows 11", "windows update", "troubleshooting"]
excerpt: 'Windows 11 KB5135566 can fail to install with error 0x800f081f. What Microsoft lists as known issues, what the Bluetooth fix covers, and what is unconfirmed.'
header:
  image: https://images.frontbuffer.net/posts/windows-11-kb5135566-fails-with-0x800f081f-what-we-know/og.png
  overlay_filter: 0
author_profile: false
read_time: true
share: true
---

Some Windows 11 PCs fail to install the December 2026 security update KB5135566, and error 0x800f081f is the one Microsoft has acknowledged. As of December 15, 2026, Microsoft's page for the update lists that error as under investigation and gives no workaround. A separate Bluetooth calling problem in the same update has been fixed by an out-of-band update.

*Checked December 15, 2026 against Microsoft's support pages for KB5135566 and KB5143901, the KB5143899 update as described by a Windows forum that quotes Microsoft, and two news reports on install failures. We did not install these updates, so everything below is what the sources say, not something we reproduced.*

## What the update is

Microsoft released KB5135566 on December 8, 2026. According to its support page, it applies to Windows 11 versions 26H2 and 25H2 (all editions) and to 24H2 Enterprise and Education. The builds are 26300.10248, 26200.10248 and 26100.10248. Windows 11 26H1 gets a separate update, KB5135564, which is not covered by the install-failure reports we found.

The page lists these changes:

- Security fixes, plus data that helps devices pick up the new Secure Boot certificates.
- For new users, the Copilot key opens Microsoft 365 Copilot instead of Settings.
- A fix for PCs that failed to start with virtualization-based security on, if they had an old PxHlpa64.sys driver.
- A fix for SQL Server linked connections that stayed open, and one for printing certain images from Word.
- Build revision numbers now have five digits, which can matter for scripts that assume four.

Microsoft also says there is no non-security preview update in the second half of December.

## The three known issues Microsoft lists

1. **Bluetooth hands-free calling might fail.** Paired phones still connect, but calling through apps that use the Hands-Free Profile does not work, including Phone Link calling. Bluetooth speakers and headphones are not affected. Microsoft marks this as resolved in updates released December 11, 2026 (KB5143899) and later.
2. **Autodesk Desktop Connector files might become unreadable.** Microsoft is investigating. The workaround is an enterprise mitigation through a Microsoft Support for business case.
3. **Install fails with error 0x800f081f.** Microsoft added this on December 14. It says installation may fail, sometimes at 99 percent, on devices that installed an update released on or after October 28, 2026, such as KB5127936. Status: under investigation. No workaround is listed.

## What the error reports show

Windows Report wrote that KB5135566 was not installing for many users, with 0x800f0989, 0x800f0993 and 0x800f081f among the codes. Pure Infotech describes the same set of errors and notes that several people saw them with last month's cumulative update too. Microsoft's page names only 0x800f081f, so the other two codes are user reports, not something Microsoft has confirmed.

## The Bluetooth fix

KB5143899 is the December 11 out-of-band update. A Windows forum thread quoting Microsoft says it fixes the hands-free calling problem and brings builds 26200.10253 (25H2) and 26300.10253 (26H2). Windows Update and Microsoft Update deliver it automatically, and a standalone package exists in the Microsoft Update Catalog. For 26H1, Microsoft's page for KB5143901 lists the same Bluetooth fix.

The forum thread also shows Microsoft's own page repeating the 0x800f081f known issue for KB5143899, so installing the out-of-band update is not a confirmed way around it. One forum user said Phone Link still could not dial out after installing, while another reported no problems. That is anecdotal.

## What you can reasonably do

- **If the update installed:** nothing is needed for the Bluetooth issue once KB5143899 or later is on the PC. Check Settings, Windows Update, Update history to see which one you have.
- **If it fails with 0x800f081f:** Microsoft lists no fix, so retrying later and watching the KB5135566 page for changes is the sourced advice. We would not follow registry tweaks from forums without a Microsoft source.
- **If you manage PCs for work:** the Autodesk and Bluetooth mitigations go through Microsoft Support for business, not a public download.

## What we could not confirm

- Why some PCs fail with 0x800f081f, or when Microsoft will fix it.
- Whether 0x800f0989 and 0x800f0993 share the same cause.
- How many devices are affected. The reports we found do not give numbers.
- Whether KB5143899 installs cleanly on a PC that already failed KB5135566.

---
Sources:
- [December 8, 2026 KB5135566 (OS Builds 26300.10248, 26200.10248 and 26100.10248), Microsoft Support](https://support.microsoft.com/kb/5135566)
- [December 11, 2026 KB5143901 (OS Build 28000.3784) Out-of-band, Microsoft Support](https://support.microsoft.com/en-us/help/5143901)
- [KB5143899 Windows 11 Out-of-band Cumulative Update, Windows 11 Forum](https://www.elevenforum.com/t/kb5143899-windows-11-out-of-band-cumulative-update-build-26200-10253-25h2-and-26300-10253-26h2-dec-11.51551/)
- [Windows 11 KB5135566 isn't installing for many users, Windows Report](https://windowsreport.com/windows-11-kb5135566-isnt-installing-for-many-users-with-error-0x800f0989-0x800f0993-0x800f081f-and-more/)
- [KB5135566 for Windows 11 fails to install with recurring errors for some users, Pure Infotech](https://pureinfotech.com/kb5135566-windows-11-installation-problems/)

