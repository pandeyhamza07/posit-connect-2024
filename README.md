<h1 align="center">Posit Connect 2024 - Data Science Publishing Platform for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1f6feb?style=flat" alt="Version 2026"></p>

<p align="center"><i>Posit Connect 2024 - publishing platform, scheduled reports, dashboard access control, API deployment</i></p>

<p align="center"><img src="./assets/cover.png" alt="Posit Connect 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open Install Guide</h2>

<p align="center">
  <a href="https://pandeyhamza07.github.io/posit-connect-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds
​
* Posit Connect 2024 is a Windows publishing platform for sharing data science content, with built-in scheduled rendering and access control.
* On day one you publish your first report, set a schedule, and invite a viewer to a dashboard.
* After you press Publish, the item appears in your content list with a live URL and is ready to share.

## First 3 clicks

1. Click **Content > Publish** and select the report or app file you want to upload.
2. In the publish dialog, pick a destination server and click **Publish** to push the item live.
3. Click the new item's **Access** tab and add a user or group to control who can view it.
​
## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New content item |
| Ctrl+S | Save current content |
| Ctrl+P | Open publish dialog |
| F5 | Refresh content list |
| Ctrl+R | Render report now |
| Ctrl+Shift+S | Open schedule editor |
| Ctrl+L | Open access control panel |
| Ctrl+E | Open API keys panel |
| Ctrl+Shift+V | Preview content as viewer |
| F1 | Open help panel |

## Next steps

* **Schedule a report** - Set a daily or weekly render time for a live report and check the run log.
* **Manage API keys** - Create a key for a deployed model and test a request from the API panel.
* **Group access rules** - Create a viewer group and apply it to several dashboards at once.

## FAQ

### How do scheduled renders know when to run?

Each content item carries its own schedule. Set the time and frequency in the schedule editor, and the server triggers a render at that moment.
​
### Can viewers see a dashboard without logging in?

Only if you allow it. By default, dashboards require an authenticated account; you can grant wider access per item from the Access panel.

### Where do deployed model APIs live?

Every API-published model gets its own endpoint URL on your server, listed in the item's API keys panel alongside the keys you create for it.

## Notes

Posit Connect is a trademark of Posit Software, PBC. Windows is a trademark of Microsoft Corporation. This page describes Posit Connect 2024 for Windows 10/11; feature names and UI may differ slightly by build.

<!-- m:ace843d193 -->

