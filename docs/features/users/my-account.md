---
description: Set your own theme, dashboard layout, API tokens, and Kavita reading sync from the My Account page
---

# My Account

!!! info "New in v7.5"
    The **Kavita** pane is new in **v7.5**. **Appearance** and **Dashboard Layout** arrived in v6.3, and **API Tokens** in v6.2.

**My Account** (`/account`) is where *every* user — Reader included — manages the things that belong to them alone. It has four panes.

| Pane | What it controls | Who can change it |
| --- | --- | --- |
| **Appearance** | Your Bootswatch theme. | Every user, for themselves. |
| **Dashboard Layout** | The order of the homepage sections, and which are hidden. | Every user, for themselves. |
| **API Tokens** | Your own tokens for `/api/v1` and the mobile/desktop clients. | Every user, for themselves. A Store Owner can also mint and revoke tokens for any account from [Settings → Users](managing-users.md). |
| **Kavita** | Your own Kavita auth key, for importing what you've read in Kavita. | Every user, for themselves, once the Store Owner has [set up the Kavita server](../app-settings/download-settings.md#kavita-reading-sync). |

## Getting there

Once there's a session, the top navigation gains a **person-icon dropdown** with **My Account**, **API Tokens**, and **Logout**.

!!! info "Single-user installs look exactly the same"
    The person-icon dropdown only appears when there's a session, so an install running in [implicit-owner mode](index.md#the-two-operating-modes) is visually unchanged. You still reach My Account from the **gear <i class="bi bi-gear-fill"></i> menu**.

## How your settings resolve

Each personal setting resolves in three steps, stopping at the first one that exists:

1. **Your personal override** — what you set here.
2. **The owner's site default** — what the Store Owner set in [Personalization](../app-settings/personalization.md).
3. **The hardcoded default** — CLU's built-in fallback.

A user with **no override follows the site default**. That is not a copy of it — it tracks it, so when the owner changes the site default your view changes with it.

Each pane shows a badge telling you which state you're in:

| Badge | Meaning |
| --- | --- |
| **Following site default** | You have no override. The owner's default applies now and will keep applying if they change it. |
| **Custom** | You have set a personal override. The owner's default no longer affects you. |

The **Reset** button on a pane deletes your override and returns you to *Following site default*.

## Appearance

![My Account — Appearance](../../assets/users/account-appearance.png){: .center-image}

/// caption
The Appearance pane, showing the theme picker with a Custom badge and a Reset button.
///

Pick any of CLU's Bootswatch themes. The change is yours alone — a Reader choosing a dark theme does not alter what the owner or anyone else sees.

!!! note
    The **Default** theme and the **Zephyr** theme are the only officially supported themes. The rest are provided as-is.

## Dashboard Layout

![My Account — Dashboard Layout](../../assets/users/account-dashboard.png){: .center-image}

/// caption
The Dashboard Layout pane. Reorder sections and hide the ones you don't use.
///

Reorder the homepage sections and hide any you don't want. Hiding **Discover** now hides it for you, not for everybody.

For an explanation of each section, see the [Collection](../collection/index.md#sections) page.

## API Tokens

![My Account — API Tokens](../../assets/users/account-tokens.png){: .center-image}

There are two ways an account gets a token:

- **Self-service** — you mint your own here. A token only ever authenticates as its owner, so it grants no privilege you don't already have.
- **Owner-minted** — a Store Owner mints one for any account from the user modal in [Settings → Users](managing-users.md).

!!! warning "Shown once"
    Tokens are stored **hashed**. The plaintext value is displayed exactly **once**, when it's created. Copy it immediately — if you lose it, you must revoke the token and mint a new one.

### What a token can reach

- **`/api/v1`** resolves the bearer token to its user, so reading progress, favorites, and library scope all land on the right account. Reader and Clerk tokens are **library-scoped** — a token cannot reach files outside its user's [grants](library-and-folder-access.md).
- **The legacy global token still works** and maps to the Store Owner, so existing clients keep running untouched.
- **`/api/insights`** accepts the same tokens as an optional `Authorization: Bearer <token>` header. With a token, the reading counters reflect that user; without one they reflect the Store Owner, so existing tokenless widgets are unchanged. An unknown or malformed token returns **401**.

### OPDS

OPDS reader apps sign in with either the account's username and password (**HTTP Basic Auth**) or one of these tokens, sent as `Authorization: Bearer <token>` *(new in v7.6)*. A token is the better choice when the app supports it: the app never stores your password, and you can revoke the token on its own. Every feed is filtered to the signed-in user, and bad credentials return **401**. In [implicit-owner mode](index.md#the-two-operating-modes) OPDS stays auth-free. See [Reading in OPDS Apps](../collection/opds.md).

### Revoking a token

Revoking takes effect immediately. Any client still using that token starts getting **401** on its next call, so re-authenticate the client with a fresh token before you revoke the old one if you want no interruption.

## Kavita

!!! info "New in v7.5"
    Requires **Kavita 0.9 or newer**.

<!-- TODO: screenshot — My Account, Kavita pane (assets/users/account-kavita.png) -->

Import what you've read in Kavita into your CLU account. Nothing is sent to Kavita, and anything you've already read in CLU is left as it is. See [what gets imported](../app-settings/download-settings.md#what-gets-imported) for the full rules.

!!! info "The Store Owner sets up the server first"
    Until the Store Owner has added the Kavita server under [Settings → Integrations → Komga and Kavita](../app-settings/download-settings.md#kavita-reading-sync), this pane shows *"Kavita sync has not been set up on this server"* and there is nothing to fill in.

### Linking your Kavita account

1. In **Kavita**, open **User Settings → Manage Auth Keys** and create a key.
2. In CLU, open **My Account → Kavita** and paste it into **Your Kavita auth key**.
3. Click **Save and Test**. CLU checks the key with Kavita before storing it, so a bad key is rejected on the spot.

Once linked, the badge changes from **Not linked** to **Linked**, and the pane shows the Kavita user the key belongs to. The key is stored encrypted, is never shown again, and is only used to read your own progress. To replace it, paste a new key and click **Save and Test** again.

### Syncing

Your progress is imported on the [schedule the Store Owner set](../app-settings/download-settings.md#sync-schedule_1). Click **Sync Now** to import it immediately. The sync runs in the background and reports how many issues came in as **read** and **in progress**.

After a sync the pane shows the **Last sync** time, what was **Imported last time**, and a one-line summary of everything else Kavita reported, such as issues that were already up to date or [could not be matched to a file in CLU](../app-settings/download-settings.md#what-gets-imported). Only progress on files in [folders you've been granted](library-and-folder-access.md) is imported.

| Badge | Meaning |
| --- | --- |
| **Not linked** | No auth key saved. |
| **Linked** | The key works and the last sync succeeded. |
| **Last sync failed** | The last run hit an error, shown in red below the summary. The next run tries again. |
| **Key rejected** | Kavita refused your key, usually because it was deleted or regenerated in Kavita. Scheduled syncs skip you until you save a new one. |

Only one Kavita sync runs at a time for the whole install, so **Sync Now** is refused while a scheduled run or another user's sync is still going. Try again in a moment.

### Unlinking

**Unlink** makes CLU forget your auth key and stop importing your progress. Reading history that was already imported stays in CLU.

## No migration on upgrade

!!! info "No migration"
    Upgrading changes nothing. Every account starts out with **no overrides**, which means every account follows the site default — exactly the behavior you had before per-user settings existed. Nobody's view changes until they choose to change it.
