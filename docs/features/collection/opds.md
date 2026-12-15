---
description: Read your CLU library in Panels, Chunky, KyBook and other OPDS reader apps, with page streaming, search, reading lists and read tracking
---

# Reading in OPDS Apps

!!! info "Rebuilt in v7.6"
    OPDS gained page streaming, search, Publisher and Series browsing, Want to Read, On the Stack and Reading Lists feeds, Bearer-token sign-in, and read tracking in **v7.6**.

CLU serves an **OPDS catalog** that comic reader apps can browse, search and read from. Apps that support **OPDS-PSE** page streaming (Panels, Chunky, KyBook and others) open an issue straight away and fetch only the page on screen, instead of downloading the whole file first.

<!-- TODO: screenshot — the CLU catalog root in a reader app (assets/collection/opds-root.png) -->

## Adding CLU to a reader app

Add a new OPDS catalog in your app and point it at:

```
https://your-clu-address/opds/
```

If CLU runs on a subpath behind a reverse proxy (for example `https://example.com/clu`), include it: `https://example.com/clu/opds/`.

### Signing in

| Your install | What the app sends |
| --- | --- |
| No account has a password ([implicit-owner mode](../users/index.md#the-two-operating-modes)) | Nothing. The catalog is open, as before. |
| Login is on | Your CLU **username and password** (HTTP Basic auth), **or** an [API token](../users/my-account.md#api-tokens) as `Authorization: Bearer <token>`. |

A token is the better choice when your app supports it: the app never stores your password, and you can revoke the token on its own from [My Account](../users/my-account.md#api-tokens).

!!! warning "Single sign-on doesn't cover reader apps"
    With [single sign-on](../users/single-sign-on.md) on, reader apps don't go through your auth proxy's login. Give each app an API token, or set a CLU password on the account it uses.

Every feed shows only what the signed-in user may read. Issues in [folders you haven't been granted](../users/library-and-folder-access.md) are left out, and a hand-typed link to one returns **404**.

## What's in the catalog

The root of the catalog offers:

| Entry | What it lists |
| --- | --- |
| **Publishers** | Publisher → Series → Issues, built from each comic's `ComicInfo.xml`. Issues are listed in issue order. |
| **Series** | Every series, then its issues. |
| **Folders** | Your libraries as folders, the same as the [File Manager](../file-management/index.md). This was called **Browse** before v7.6. |
| **Want to Read** | The issues and folders you marked [Want to Read](series.md). This was called **Reading List** before v7.6. |
| **On the Stack** | The next unread issue of each series you subscribe to and each reading list you bookmarked, most recently read first. Capped at 100. |
| **Reading Lists** | Every [reading list](reading-lists.md), newest first, with a line like *12 of 40 read · 38 in library*. A list opens to its issues in reading order. |

Issue entries are titled `Series #Number: Title` and carry the year, publisher, writers and summary, so an app can show them without opening the file.

!!! note "Publishers and Series cover tagged CBZ files"
    The metadata feeds are built from `ComicInfo.xml`. Untagged files, PDF and EPUB are reached through **Folders**. A CBR shows up there only if it was tagged before.

### Search

Apps with a search box can search the library by file name, series or title. Search needs at least two characters and lists CBZ and CBR files.

### Large folders

Folders, search results and lists are sent in pages of 100 entries, with links to the next page. Most apps load the next page as you scroll. An app that ignores those links shows only the first 100.

## Page streaming

Each issue carries a page-stream link (OPDS-PSE 1.2) with the page count and the page you last reached in CLU, so an app can offer to resume.

- Pages are sent at a width that fits the device. A page is never enlarged.
- **CBR files are decoded on the server**, so they open on devices with no RAR support.
- WebP and BMP pages are sent as JPEG, because OPDS-PSE allows only JPEG, PNG and GIF.
- The page count is filled in the first time a feed lists a file. On a very large folder some entries may get their stream link on the next refresh.

## Read tracking

**When you finish an issue in a reader app, CLU marks it read** for your account, the same way the [web reader](reading.md) does: the read counts toward your stats and [Insights](../insights/index.md), and the issue's bookmark is dropped.

OPDS gives an app no way to say what you read, so CLU works it out from the pages the app streams:

- **The finish line** is the web reader's: the second-to-last page for an issue of 10 pages or more, otherwise the last page.
- **It has to look like reading.** The last few pages must arrive with pauses of a few seconds between them. An app caching an issue for offline reading, or a jump straight to the last page, does not mark it.

It is built to miss a read rather than mark an issue you didn't read. An issue you have already read is left alone, so reading it again doesn't move its date.

**What isn't tracked:** your reading position, time spent, and Metron scrobbles. Reading in an app never moves the position CLU shows, because apps fetch pages ahead of the one on screen.

**Turn it off** under **Settings → Integrations → API and OPDS → OPDS Reader Apps**: *Mark issues read when finished in an OPDS reader app*. It is on by default.

!!! note "Known limits"
    A bulk download slower than about 4 seconds a page looks like reading and is marked. If you resume close to the end of an issue, or your app reads from its own downloaded copy, the read is not marked.

## Related

- [API Tokens](../users/my-account.md#api-tokens): make a token for a reader app.
- [Library & Folder Access](../users/library-and-folder-access.md): what each user can see.
- [Reading](reading.md): the web reader.
