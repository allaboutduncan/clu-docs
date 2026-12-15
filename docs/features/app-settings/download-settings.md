# Download and API Settings

The settings on this page are related to downloading files and connecting to various APIs for information OTHER than metadata. That is covered in the [Metadata Providers](metadata.md) page.

!!! info "Where these live since v7.6"
    The old **Download and API** tab was split up when Settings became a sidebar:

    * **API Download Configuration** (custom headers), **Download Provider Priority**, **PixelDrain API Key** and the **GetComics Wanted Issues Simulation**: **Downloads → Direct Downloads**
    * **Search Variant Settings**: **Downloads → Search Variants**
    * **Client API Access** and **OPDS Reader Apps**: **Integrations → API and OPDS**
    * **Komga** and **Kavita Reading Sync**: **Integrations → Komga and Kavita**

    Each of those sections has its own **Save** button.

### API Download Configuration <a href="#api-configuration" id="api-configuration"></a>

![Download and API Settings](../../assets/settings/download-settings.png){: .center-image}

Depending on your authentication/VPN/etc to protect your site, this setting will allow you to pass custom auth variables or anything else in the header. Simply enter the content you need to pass as JSON. These options, along with the Chrome extension, will let you `click` links and send them to CLU to be downloaded to your `/watch` folder.

The example provided shows you how to pass Client ID and Client Secret to authenticate to your site.

```json
{
    "CF-Access-Client-Id":"you-client-id",
    "CF-Access-Client-Secret":"your-secret"
}
```

## Download Provider Priority

![Download Provider Priority](../../assets/settings/download-providers.png){: .center-image}

This section allows you to set the priority of the download providers. This is used by the app to determine the order in which to try the download providers when downloading files.

Use the up and down arrows to move the download providers up and down in the list. The higher the provider is in the list, the higher the priority it has. If one provider fails, the download will be retried with the next provider in the list.

!!! info "Usenet download clients"
    Usenet (SABnzbd / NZBGet) and DC++ clients and Newznab indexers are configured under **Settings → Downloads → Clients and Indexers**, not here. See [Usenet Downloads](../usenet/index.md) and [DC++ Downloads](../dcpp/index.md) for setup, and [Source Priority](../usenet/source-priority.md) for choosing between GetComics, Usenet and DC++.

### PixelDrain API Key

For the [File Downloads](../../features/file-downloads/index.md) feature, you can bypass daily limits by entering your API key in this field. 

!!! Recommended Provider
    PixelDrain is a recommended service. $10 of [Pre-Paid service](https://pixeldrain.com/home#) should easily last you all year and you'll see download speed improvements with 5GB downloads in a matter of minutes.

## Search Variant Settings

Configure how GetComics handles different publication types and format variants during search matching.

| Setting | Description |
| --- | --- |
| **Publication Types** | Comma-separated types that create a **different series** (e.g. "Batman Annual" is distinct from "Batman"). Example: `annual,quarterly`. |
| **Variant Types** | Comma-separated format variants that can optionally be **accepted** when searching (e.g. TPB, Omnibus, Hardcover editions). |
| **One-Shot Folders** | Folder names whose files are **unrelated single issues** (e.g. one-shots). In bulk metadata, each file in these folders is matched **individually** from its own filename and **no** `cvinfo`/`series.json` is written. Matched by folder name. |
| **Download Packs** | Whether automatic downloads may satisfy a missing issue with a **multi-issue pack**. See below. |

### Download Packs

A **pack** is a download that holds **more than one issue** — "Batman #1–50", or the "#1–15" part of a GetComics post that's been split into several downloads.

| Switch | What CLU does |
| --- | --- |
| **On** | The [scheduled download](schedules.md#getcomics-auto-download-schedule) and **[Check for Missing Issues](../pull-list/wanted.md#check-for-missing-issues)** will take a pack containing a missing issue **when no single-issue download is found**. A single issue still wins if one exists. |
| **Off** *(default)* | A missing issue that only exists inside a pack stays missing. |

!!! warning "Default: off, and it's worth leaving off unless you mean it"
    A pack can be **tens of gigabytes**, fetched to satisfy one missing issue — and a wanted list with twenty gaps in one series can pull the same 50-issue pack for each of them.

**What this switch does *not* affect:**

- **Downloads you pick yourself** from a [search window](../file-downloads/send.md#the-search-modal). The search window **marks packs**, so choosing one is always an explicit decision of yours, whatever the switch says.
- **[Weekly Packs](../pull-list/weekly.md)**, which are a separate feature with their own settings.

!!! info "This is what FALLBACK in the search results means"
    A pack containing your issue scores as **FALLBACK** rather than **ACCEPT** — the same ACCEPT / FALLBACK / REJECT vocabulary the [wanted-issues simulation](#getcomics-wanted-issues-simulation) reports.

    **FALLBACK is a score, not a decision to download.** Whether a FALLBACK result is ever actually taken automatically is what this switch controls.

### How variants are matched

!!! info "Fixed in v6.5 — plurals score like their singulars"
    **Variant Types** are no longer matched literally. "Annuals", "TPBs", "Quarterlies", "Omnibuses" and "Galleries" are matched by their corresponding singular keyword, so you **don't** need to add plural forms to the list yourself.

    If you added plurals by hand to work around this, they're harmless — just redundant.

!!! info "Fixed in v6.5 — an Annuals add-on is not a different series"
    "Batman #1–50 + Annuals" is still a **Batman #1–50** pack. It used to be rejected as a different series because "Annual" is a **Publication Type**, and matching the word anywhere in the title was enough to disqualify the whole release.

## GetComics Wanted Issues Simulation

Simulate the full wanted-issues search across all tracked series. It shows exactly what *would* be searched, found, scored, and downloaded — **without making any actual downloads** — so you can tune your matching before letting auto-download run.

Optionally enter a **Series ID** to simulate a single series (leave empty for all), then click **Run Simulation**. Results are summarized into counts — **Searched**, **Accept**, **Fallback**, **No Match**, **No Results** — with a per-issue table (Series, Issue, Year, Decision, Score, Best Match, All Results).

<!-- TODO: screenshot — GetComics Wanted Issues Simulation results -->

## Client API Access

Generate a long-lived **bearer token** for the offline mobile/desktop reader app. The client sends it as `Authorization: Bearer <token>` on every request to `/api/v1/*`.

- **API Token** — click **Generate Token** to create one; use the show/hide and copy buttons to grab it. Click again to **rotate** (which revokes the old token).
- **Default browse mode for the API** — choose how the reader navigates your library by default:
    - **Metadata view** groups by publisher / series read from each file's `ComicInfo.xml`.
    - **Filesystem view** mirrors the folders under your data directory — the same as the main `/collection` browser.
    - Clients can override per request with `?mode=metadata` or `?mode=filesystem`.

!!! warning "Treat the token like a password"
    Anyone with this token can read your library and reading progress over `/api/v1/*`. Rotate it to revoke access from old clients.

### Per-user tokens

The token on this page is the **legacy global token**. It still works and resolves to the [Store Owner](../users/roles.md), so existing clients keep running untouched.

Alongside it, every account has its own tokens, minted either by that user from [My Account](../users/my-account.md#api-tokens) or by the owner from [Settings → Users](../users/managing-users.md):

- `/api/v1` resolves a bearer token to its user, so reading progress, favorites, and library scope land on the right account.
- **Reader and Clerk tokens are library-scoped.** A token can't reach files outside its user's [library and folder grants](../users/library-and-folder-access.md) — the same 403s apply as in the browser.
- `/api/insights` accepts the same tokens as an optional header. Without one it reports the Store Owner's numbers, so existing tokenless widgets are unchanged.

**OPDS** reader apps sign in with the account's username and password (HTTP Basic Auth) or a per-user token as `Authorization: Bearer <token>` *(new in v7.6)*. Every feed is filtered to the signed-in user. In implicit-owner mode OPDS stays auth-free. See [Reading in OPDS Apps](../collection/opds.md).

## OPDS Reader Apps

!!! info "New in v7.6"

**Mark issues read when finished in an OPDS reader app** is on by default. When it's on, an issue you read to the end in a reader app is marked read for your account. Turn it off if your app downloads issues in a way that gets marked by mistake. See [Read tracking](../collection/opds.md#read-tracking) for how CLU decides.

<!-- TODO: screenshot — Client API Access token + browse-mode toggle -->

## Komga Reading Sync

![Komga Reading Sync](../../assets/settings/komga-sync.png){: .center-image}

!!! info "Komga sync is shared, not per user"
    Komga sync targets a **single shared server and account**, attributed to the [Store Owner](../users/roles.md). In a multi-user install everyone's imported progress lands on that one connection. See [Per-User Data](../users/personal-data.md#still-shared). [Kavita sync](#kavita-reading-sync) is per user.

This section allows you to import your reading progress from Komga. Once imported, your reading history will be available in all [Library Insights](../../features/insights/index.md) sections. This will allow you to see your reading progress in the context of your entire collection.

Additionally, books you have started in Komga will marked as "In Progress" in CLU and when opened, will resume reading from where you left off in Komga.

### Server, Username and Password

These fields are used to connect to your Komga server. The URL should be the base URL of your Komga server. The username and password are the credentials for your Komga server. 

### Library Path Mapping

In order to correctly map your reading progress, CLU needs to know where your files are located on your Komga server. For each libray you have configured in CLU, simply enter the path to the files on your Komga server. When imported, files will be matched based on the relative path from the library path you provide here.

### Sync Schedule

This section allows you to setup a continual sync between CLU and Komga. This is a one way sync from Komga to CLU. It will not update Komga with any changes made in CLU.

**Frequency:** This will enable the sync between CLU and Komga. This is disabled by default. You can select **Daily** or **Weekly** for the sync frequency.

**Sync Interval (hours):** Set the timing for syncing your reading progress from Komga. The interval is set in hours. 

#### Sync Status

This section will display the status of the sync between CLU and Komga. It will display the *Last Sync* timestamp, *Total Read Issues Synced* and *Total In Progress Issues Synced*.

#### Save, Test Connection and Sync Now

- **Save:** Saves the settings in this section.
- **Test Connection:** Tests the connection to your Komga server. If successful, it will display a *Connected* indicator.
- **Sync Now:** Triggers an immediate sync between CLU and Komga. You can trigger a one-time sync anytime you'd like by clicking this button.

## Kavita Reading Sync

![Kavita Reading Sync](../../assets/settings/kavita-sync.png){: .center-image}

This section imports reading history and in-progress books from a Kavita server into CLU. Like the Komga sync, it is **one way**: CLU reads from Kavita and never writes to it.

!!! info "Kavita sync is per user"
    Unlike [Komga sync](#komga-reading-sync), Kavita sync is **per user**. Kavita only reports reading progress for the account a key belongs to, so the setup is split in two:

    - The **[Store Owner](../users/roles.md)** sets the server, the library path mapping and the schedule here.
    - **Each user** links their own Kavita auth key under [My Account → Kavita](../users/my-account.md#kavita), and their Kavita progress lands on their own CLU account.

    On a single-user install you do both yourself.

### Server URL

The full URL of your Kavita server, starting with `http://` or `https://` (for example `http://192.168.1.100:5000`). There is no username or password here, because each user supplies their own auth key.

!!! warning "Changing the server URL resets what CLU remembers importing"
    CLU keeps a log of what it has imported from Kavita so that a read you later un-mark in CLU isn't imported again. That log belongs to the server it came from, so pointing CLU at a different Kavita server clears it.

### Library Path Mapping

For each library configured in CLU, enter the folder **Kavita** sees those same files at (the **Kavita Path Prefix**, for example `/comics`). Files are matched on the path relative to that prefix.

A file that no mapping covers is matched by its **filename** instead, so the mapping is optional but recommended:

- A filename that exists exactly once in CLU is matched.
- A filename that exists in more than one place is matched only if its parent folder name also agrees. Otherwise it is skipped rather than risk marking the wrong comic as read.

### Sync Schedule

| Field | Description |
| --- | --- |
| **Frequency** | **Disabled** *(default)*, **Daily** or **Weekly**. |
| **Time** | When the sync runs, shown in your configured [timezone](system-settings.md). |
| **Day** | The day of the week. Shown only for a **Weekly** schedule. |
| **Next run** | When the next scheduled sync will happen. |

A scheduled run syncs **every linked user** whose key is still valid. After the first sync, a series that Kavita says hasn't been read since the previous sync is skipped, so later runs are quick.

### Linked Accounts

A table of every CLU user who has linked a Kavita account: the **CLU user**, the **Kavita user** their key belongs to, a **Status**, the **Last sync** time with a short summary of what that run found, and how many issues were imported as **Read** and **In progress**.

| Status | Meaning |
| --- | --- |
| **Linked** | The key works and the last sync succeeded. |
| **Last sync failed** | The last run hit an error (shown beside the badge), such as the Kavita server being unreachable. Whatever was imported before the error is kept, and the next run tries again. |
| **Key rejected** | Kavita refused the user's auth key. That user is skipped until they save a new key under [My Account](../users/my-account.md#kavita). |

No one's auth key is ever shown here. Keys are stored encrypted.

### Save and Sync Everyone Now

- **Save:** The Kavita settings are saved with the **Komga and Kavita** section's **Save** button.
- **Sync Everyone Now:** Saves any unsaved Kavita settings, then starts a sync for every linked user in the background. Only one Kavita sync runs at a time, so this is refused while another one (scheduled, or started by a user) is still going.

There is no **Test Connection** button here. The connection is tested when a user saves their auth key.

### What gets imported

**Kavita only ever adds to CLU.** Nothing you've already recorded in CLU is overwritten or removed.

| In Kavita | In CLU |
| --- | --- |
| An issue you finished | Marked **read**, with Kavita's read date. If CLU already has it as read, CLU's entry is left as it is, including its date and time spent. |
| An issue you're partway through | Marked **In Progress** at Kavita's page, so opening it resumes where you left off. Your position only moves if Kavita is further along, or if Kavita's progress is the more recent of the two. Time spent is kept. |
| An issue you un-marked as read in CLU after it was imported | Not imported again. |

Imported reads appear in all [Library Insights](../insights/index.md) sections and the reading timeline, with publisher and credits filled in from CLU's own file data.

Some progress is skipped, and the sync summary says how much:

| Summary text | Why it was skipped |
| --- | --- |
| **already up to date in CLU** | CLU already has the read, or is at least as far along. |
| **not found in CLU** | No path mapping or filename matched. Check the [Library Path Mapping](#library-path-mapping_1). |
| **matched more than one CLU file** | The filename exists in several places and no mapping settled it. |
| **outside your folders** | The file is in a folder the user hasn't been [granted](../users/library-and-folder-access.md). |
| **not a single comic file** | Kavita's entry is an EPUB, or spans several files, so its progress can't be assigned to one comic. |

## Download client groups

| Group | Clients | Docs |
| --- | --- | --- |
| `usenet` | SABnzbd, NZBGet | [Usenet Downloads](../usenet/index.md) |
| `dcpp` | AirDC++ | [DC++ Downloads](../dcpp/index.md) |

**Activating AirDC++ does not deactivate SABnzbd.** The two sources are independent and can both be active at once — you can only have one active client *within* each group.

Existing clients backfill to the `usenet` group automatically on upgrade, so nothing changes for an install that was using Usenet before.

Which sources the nightly [auto-download](../pull-list/wanted.md) job actually uses is a separate question, governed by [Source Priority](../usenet/source-priority.md).

!!! info "Changed in v6.8: a source is on only while it's in the priority list"
    Source Priority now has an on/off switch per source, and saves only the sources that are on. Some things to know:

    * **A source is used only while it's in the list.** Configuring and activating a client doesn't add it.
    * **The last source can't be switched off.**
    * **Usenet and DC++ are no longer on by default.** On a new install, the list is GetComics alone. Before v6.8, the Settings page defaulted to all three, so the first reorder switched Usenet and DC++ on without asking.
