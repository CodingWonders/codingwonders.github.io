---
date: 2026-12-19
categories:
  - release
  - Discovery
---
# DISMTools 0.9 Preview 4 - Now available

The fourth preview of DISMTools 0.9 is now available, with new features and enhancements.

<!-- more -->

[Download this release](https://github.com/CodingWonders/DISMTools/releases/tag/v0.9_pre_26122)

## What's new?

### Preinstallation Environment Helper

- ISO file labels can now be customized and can now be created with UEFI boot binaries only

<p align="center">
    <img src="https://github.com/user-attachments/assets/86cf8f8a-e5c3-4497-9ef6-25e7dbf6f981"/>
</p>

### Unattended answer file features

- UnattendGen has been updated to the latest version

### Image Tasks

- **Change History** lets system administrators keep track of the changes they perform on their images from within DISMTools. Changes can also be reverted and exported to presets:

<p align="center">
  <img src="https://github.com/user-attachments/assets/ceca9bf1-5263-4d3f-8d4f-fa43168641a9"/>
</p>

- Image modifications are now more reproducible with support for NTLite presets, as well as the new DISMTools Preset format:

<p align="center">
  <img src="https://github.com/user-attachments/assets/8624d47a-9bc4-43a4-aa17-b0695a546d65"/>
</p>

!!! note

    Some configurations from NTLite presets (component removal and tweaks) are not yet supported. If you would like to add support for these features, why not chip in?

- The Driver Pack Creator has been updated with several improvements:
  - Support for Dell and Lenovo model catalogs has been added
  - You can now search for specific models
  - General fixes and improvements

### Miscellaneous

- Background processes have received significant speed improvements
- News feed sources can now be configured on the home screen:

<p align="center">
    <img src="https://github.com/user-attachments/assets/f794342d-fe79-49e8-8b1c-834e30401704"/>
</p>

## What's fixed?

- Fixed some memory leaks
- Fixed issues with system service restore from the system service manager
- Fixed an issue where self-signed SSL certificate creation would fail when preparing the System Deployment Services on Windows Server 2012

## How do I begin?

As always, you can begin contributing to the project by [**downloading this version today**](https://github.com/CodingWonders/DISMTools/releases/tag/v0.9_pre_26122) and **reporting feedback to us**.

<p align="center">
  <img src="https://codingwonders.github.io/pictures/dt_relnotes/report_feedback.png">
</p>

Feedback is very crucial for the success of this project.

If you want to help us with something else (like documentation or artwork), we also welcome your suggestions. The help documentation content pages are available on [GitHub](https://github.com/CodingWonders/dt_help) and we encourage you to **contribute to them** so that we can make DISMTools easier to use.

<p align="center">
    <img src="https://codingwonders.github.io/pictures/dt_relnotes/contrib_to_helpsys.png" />
</p>

This will be the final preview release for 2026. As we are getting closer to the year 2027, expect the next preview release around January 3.