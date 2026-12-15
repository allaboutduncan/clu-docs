---
description: Multiple options can be enabled / disabled from App Settings
---
# Settings

## Config Settings

Every setting is stored in CLU's database on the `/config` volume. A change made on the Settings page takes effect within a few seconds, with no restart. [Folder Monitoring](../../features/folder-monitoring/index.md) is switched on and off under **Settings → Files → Folder Monitoring**.

## App Settings

After installation, all other app options can be updated on the **Settings** page, reached from the **gear <i class="bi bi-gear-fill"></i> menu** in the top navigation.

<figure><img src="../../assets/settings/app-settings.png" alt=""></figure>
<!-- TODO: screenshot — refresh app-settings.png with the v7.6 sidebar -->

!!! info "Reorganized in v7.6"
    The nine tabs are now a **sidebar of sections**, grouped by what they're for. Each section has its own **Save** button and saves only its own settings. Old links and bookmarks to a tab (`#download-api`, `#system-perf`, `#personalization`) open the section that took over its settings.

### The sidebar

| Group | Section | What's in it |
| --- | --- | --- |
| **Library** | Libraries | Add, edit, pause and remove [libraries](libraries.md) |
| | Metadata Providers | [Provider credentials, per-library providers](metadata.md), and the `series.json` provider |
| | Metadata Rules | Automatic metadata, match validation, and [ComicInfo.xml cleanup](system-settings.md#comicinfoxml-update-settings) |
| | Missing Issues | Ignored terms and files for the [Missing Issue Check](system-settings.md#missing-issue-configuration) |
| **Files** | Folder Monitoring | [WATCH and TARGET, the monitor switch, and how archives are handled](file-settings.md#folder-monitoring) |
| | File Processing | [Directory and file processing](file-settings.md#directory-file-processing-settings), hidden directories, folder thumbnails |
| | Naming and Rename | [Custom naming, Smart Rename, and filename character cleanup](file-settings.md#custom-naming-settings) |
| | Trash Can | [Trash size and retention](file-settings.md#trash-can) |
| **Downloads** | Clients and Indexers | [Usenet](../usenet/index.md) and [DC++](../dcpp/index.md) clients, Newznab indexers, and [Source Priority](../usenet/source-priority.md) |
| | Direct Downloads | [Download provider priority, custom headers, PixelDrain, Cloudflare and private hosts](download-settings.md), and the GetComics simulation |
| | Search Variants | [Search variants and Download Packs](download-settings.md#search-variant-settings) |
| **Integrations** | API and OPDS | The [client API token](download-settings.md#client-api-access) and [OPDS reader app](download-settings.md#opds-reader-apps) settings |
| | Komga and Kavita | [Komga](download-settings.md#komga-reading-sync) and [Kavita](download-settings.md#kavita-reading-sync) reading sync |
| | Notifications | [Push notifications for downloads and wanted issues](notifications.md) |
| | Recommendations | [The recommendation service](personalization.md#recommendations) |
| **Appearance** | Site Defaults | [Default theme, page width, dashboard layout, and folder thumbnail style](personalization.md) |
| **System** | Single Sign-On | [Sign users in from an auth proxy](../users/single-sign-on.md) *(new in v7.6)* |
| | Performance and Time | [Timeouts, timezone, and cache](system-settings.md) |
| | Database | [Database stats, storage health, maintenance, and backups](database.md), plus [Database Recovery](database-recovery.md) |
| | Logging | [Debug logging](system-settings.md#logging-debugging) |
| | Schedules, Users, View Logs | Links to the [Schedules](schedules.md), [Users](../users/managing-users.md) and [Logs](logs.md) pages |

### Finding and saving a setting

- **Search settings** at the top of the sidebar filters the sections to the ones that mention what you typed.
- **One section shows at a time.** The open section is part of the address (for example `/config#naming`), so you can bookmark or share a link to it.
- **Each section saves on its own.** A section's **Save** changes only the settings in that section, never another one's. A dot on the sidebar entry, and a note by the Save button, show a section with unsaved changes.
- If a value isn't accepted, the message names the setting, for example *"Operation Timeout (seconds) must be greater than 0"*.
- **On a phone** the sidebar sits above the section, and picking an entry scrolls down to it.

!!! info "Guided Setup, Mylar3 import and Restart App"
    The page header's **More** menu holds:

    * **Run Guided Setup** walks through the setup, or checks what is configured and what needs attention. See [Guided Setup](../../getting-started/guided-setup.md). It's also in the **gear <i class="bi bi-gear-fill"></i> menu**.
    * **Import from Mylar3** imports the watchlist, download client, indexers and ComicVine key from Mylar3. See [Import from Mylar3](../mylar-import.md).
    * **Restart App** restarts CLU.

!!! info "Problem Files — new in v6.5"
    Comics CLU tried to read and couldn't are reported on their own page, reached from the same **gear <i class="bi bi-gear-fill"></i> menu**. See [Problem Files](../problem-files/index.md). Like Settings, it's [Store Owner](../users/roles.md) only.

!!! info "Schedules and Logs moved"
    Recurring jobs now live on their own [**Schedules**](schedules.md) page, and [**Logs**](logs.md) has its own page too. Both are reached from the same **gear <i class="bi bi-gear-fill"></i> menu**, alongside Settings.

!!! info "Settings is Store Owner only"
    In a multi-user install, every Settings section requires the [Store Owner](../users/roles.md) role — including by direct URL. Readers and Clerks reach their own theme, dashboard layout, and API tokens from [My Account](../users/my-account.md) instead.
