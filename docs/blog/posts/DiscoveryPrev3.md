---
date: 2026-12-05
categories:
  - release
  - Discovery
---
# DISMTools 0.9 Preview 3 - Now available

The third preview of DISMTools 0.9 is now available, with new features and enhancements.

<!-- more -->

[Download this release](https://github.com/CodingWonders/DISMTools/releases/tag/v0.9_pre_26121)

## What's new?

### Preinstallation Environment Helper

- The **DISMTools System Deployment Services** have been introduced as the successor to WDS

!!! note

    .NET 10 console and ASP.NET runtimes are required for SDS functionality. DISMTools will download and install the required frameworks for you.

- Recovery partitions created during disk configuration are now 2 GB in size
- Support for formatting and deploying to ReFS volumes has been added:

<p align="center">
  <img src="https://github.com/user-attachments/assets/0f8a0943-4bc4-45bc-9bc6-981f2ed8271d"/>
</p>

!!! note

    ReFS booting is supported on Windows 11 24H2 and later, even though it is still experimental and may not work correctly. Use it at your own risk.

### Image Tasks

- DISMTools now lets you manage installations in ReFS drives
- Driver exports can now be performed from installations in ReFS drives
- Registry hives loaded with the image registry control panel now have an ID associated to them, allowing you to have multiple instances of the image registry control panel

### Localization

- Hard-coded application strings are now localizable (#417, thanks @abdullah-erturk)
- The following languages have been added:
  - Hungarian (#413, thanks @Kiss-Denes)
  - Simplified Chinese (#416, thanks @JosephNew)
  - Turkish (#417, thanks @abdullah-erturk)

### Miscellaneous

- Application user interface controls have been revamped to make them more consistent with your color themes:

<p align="center">
  <img src="https://github.com/user-attachments/assets/681ca225-2e3e-4ad1-8cc8-ddcda65d671e"/>
</p>

- The Theme Designer now lets you create themes from images:

<p align="center">
  <img src="https://github.com/user-attachments/assets/659b3519-4e06-4c5c-aaf6-7d80a0a49b4e"/>
</p>

## What's fixed?

- Overall reliability has been improved
- Fixed a UI issue where disabled controls would be unreadable in dark color themes

## How do I begin?

As always, you can begin contributing to the project by [**downloading this version today**](https://github.com/CodingWonders/DISMTools/releases/tag/v0.9_pre_26121) and **reporting feedback to us**.

<p align="center">
  <img src="https://codingwonders.github.io/pictures/dt_relnotes/report_feedback.png">
</p>

Feedback is very crucial for the success of this project.

If you want to help us with something else (like documentation or artwork), we also welcome your suggestions. The help documentation content pages are available on [GitHub](https://github.com/CodingWonders/dt_help) and we encourage you to **contribute to them** so that we can make DISMTools easier to use.

<p align="center">
    <img src="https://codingwonders.github.io/pictures/dt_relnotes/contrib_to_helpsys.png" />
</p>

We're also working on the next preview release of DISMTools, so expect more enhancements and goodies in around 2 weeks (December 20).