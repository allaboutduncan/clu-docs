---
description: Multiple options can be enabled / disabled from App Settings
---
# Settings

## Config Settings

During installation or restart, some settings are set to default values and are persisted in the config volume

[Folder Monitoring](../../features/folder-monitoring/index.md), must be enabled/disabled during install or startup.

## App Settings

After installation, all other app options can be updated on the **Settings** page, reached from the **gear <i class="bi bi-gear-fill"></i> menu** in the top navigation.

<figure><img src="../../assets/settings/app-settings.png" alt=""></figure>

The Settings page is organized into tabs:

* **Libraries** — Add, edit, pause, and remove [libraries](libraries.md)
* **File Processing** — [File monitoring, renaming, trash, and cleanup](file-settings.md) settings
* **Download and API** — [Download provider priority, search variants, the client API token, and Komga and Kavita reading sync](download-settings.md)
* **Metadata Providers** — [Configure and prioritize metadata providers](metadata.md) per library
* **Download Clients** — [Usenet](../usenet/index.md) and [DC++](../dcpp/index.md) download clients, indexers, and [Source Priority](../usenet/source-priority.md)
* **System and Performance** — [Timeouts, timezone, cache, logging, and ComicInfo.xml cleanup](system-settings.md)
* **Database** — [Database stats, storage health, maintenance, and backups](database.md), plus [Database Recovery](database-recovery.md) *(new in v6.5)*
* **Personalization** — [Site-default theme, dashboard layout, folder art style, and recommendations](personalization.md)
* **Notifications** — [Push notifications for downloads and wanted issues](notifications.md) *(new in v6.4)*
* **Users** — [User accounts, roles, and library/folder grants](../users/managing-users.md) *(Store Owner only)*

!!! info "Guided Setup and Mylar3 import — new in v6.8"
    Two buttons sit above the tabs:

    * **Run Guided Setup** walks through the setup, or checks what is configured and what needs attention. See [Guided Setup](../../getting-started/guided-setup.md). It's also in the **gear <i class="bi bi-gear-fill"></i> menu**.
    * **Import from Mylar3** imports the watchlist, download client, indexers and ComicVine key from Mylar3. See [Import from Mylar3](../mylar-import.md).

!!! info "Problem Files — new in v6.5"
    Comics CLU tried to read and couldn't are reported on their own page, reached from the same **gear <i class="bi bi-gear-fill"></i> menu**. See [Problem Files](../problem-files/index.md). Like Settings, it's [Store Owner](../users/roles.md) only.

!!! info "Schedules and Logs moved"
    Recurring jobs now live on their own [**Schedules**](schedules.md) page, and [**Logs**](logs.md) has its own page too. Both are reached from the same **gear <i class="bi bi-gear-fill"></i> menu**, alongside Settings.

!!! info "Settings is Store Owner only"
    In a multi-user install, every Settings tab requires the [Store Owner](../users/roles.md) role — including by direct URL. Readers and Clerks reach their own theme, dashboard layout, and API tokens from [My Account](../users/my-account.md) instead.
