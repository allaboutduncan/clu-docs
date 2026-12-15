---
title: v7.6 - OPDS for Reader Apps, Smarter Duplicates, & Single Sign-On
date: 2026-12-15
categories:
  - Releases
  - Updates
authors:
  - allaboutduncan
---

v7.6 is mostly about **reading your library somewhere other than CLU**. The OPDS catalog was a folder list that reader apps could browse, but with login turned on they couldn't download anything. It's now a full catalog: page streaming, search, Publisher and Series browsing, your reading lists, and issues you finish in an app come back to CLU marked as read.

Alongside that, **Library Health checks duplicates by their pages** instead of trusting tags and file names. **Single sign-on** lets an auth proxy like Authentik or Authelia sign people in. **Settings** has traded its nine tabs for a sidebar. And the **File Manager** can finally move files on a phone.

<!-- more -->
### OPDS: A Real Catalog for Reader Apps

<!-- TODO: screenshot — the CLU catalog in a reader app (assets/collection/opds-root.png) -->

I'll start with the bug that kicked this off. Every OPDS entry linked to the same download and cover URLs the web app uses, and those sit behind the login page. A reader app has no browser session, so once you set a password, an app could browse the feed but every cover and every download was refused. The tests didn't catch it because the test app stubbed those routes out. That's fixed: everything an OPDS feed links to now lives under `/opds` and accepts the same credentials the feed did.

Then I kept going.

**Page streaming (OPDS-PSE).** Apps that support it (Panels, Chunky, KyBook and others) open an issue straight away and fetch one page at a time, sized for the screen, instead of downloading the whole file first. **CBR files are decoded on the server**, so they open on devices with no RAR support.

**Sign in with a token.** Apps can now send an API token as `Authorization: Bearer <token>` instead of your password. Make one per app from **My Account → API Tokens**, and you can revoke it without touching your password.

**A catalog you can navigate.** The root of the catalog now offers:

| Entry | What's in it |
| --- | --- |
| **Publishers** and **Series** | Publisher → Series → Issues, built from ComicInfo. Issues are listed in issue order and titled `Series #Number: Title`, with the year, publisher, writers and summary. |
| **Folders** | Your libraries as folders. This was **Browse**. |
| **Want to Read** | What you marked Want to Read. This was **Reading List**. |
| **On the Stack** | The next unread issue of every series you subscribe to and every reading list you bookmarked, the same as the dashboard. |
| **Reading Lists** | Every reading list, with your own read count, opening to its issues in reading order. |

**Search.** Apps with a search box can search by file name, series or title. Large folders and result lists are sent 100 at a time, and the app loads more as you scroll. A folder of a thousand issues used to arrive as one enormous feed.

**Finished in the app, read in CLU.** This is the one I wanted most. OPDS gives an app no way to tell the server what you read, so CLU works it out from the pages the app requests. When the app reaches the end of an issue, and the last few pages arrived at reading speed rather than all at once, CLU marks it read for your account. It counts toward your stats and Insights the same as a read in the web reader. It's tuned to miss a read rather than mark one you didn't do: caching an issue for offline reading, or jumping to the last page, doesn't count. It's on by default, and you can turn it off under **Settings → Integrations → API and OPDS**.

Every feed is scoped to the signed-in user, so nobody sees an issue in a folder they haven't been granted.

The full setup is in the new [Reading in OPDS Apps](../../features/collection/opds.md) page.

***

### Library Health: Duplicates, Verified

v7.0's **likely duplicates** were matched on tags and file names. That's fine until a tag is wrong, and then two different comics sit in a group asking you to trash one of them.

v7.6 makes the health scan record **evidence** for every CBZ it checks: the checksum and size of every page, read from the zip's directory without unpacking anything, plus a fingerprint of the cover. Every likely group is now checked against it and shows one of three verdicts:

- **Verified**: the copies share their pages, or have the same cover and nearly the same length.
- **Not verified**: not enough evidence yet, or a CBR or PDF the scan can't look inside.
- **Same tags, different covers** (or **Same name, different covers**): almost always a variant or a different book. These groups sort last, nothing in them is pre-selected, and they don't count against your score.

A new **Same pages** tier catches the case nothing else could. Writing ComicInfo.xml rewrites the archive, so a tagged copy and an untagged copy of the same comic never match byte for byte, and if their names differ the likely checks miss them too. If every page image is identical, they're now grouped and treated like exact duplicates.

The suggested keeper also changed. **A copy with more pages now beats a tagged copy that's missing some**, and each group shows why it suggested the one it did.

<!-- TODO: screenshot — Duplicate Files with Verified, Not verified and different-covers groups (assets/settings/duplicates.png) -->

Details are on the [Duplicates](../../features/problem-files/duplicates.md) page.

***

### Single Sign-On from Your Auth Proxy

A lot of you already put CLU behind Authentik, Authelia, oauth2-proxy or Tailscale, and then logged in a second time on CLU's own page. Others never set a CLU password at all and relied on the proxy, which left the port open to anything that could reach it directly.

<!-- TODO: screenshot — Settings → System → Single Sign-On (assets/users/sso-settings.png) -->

**Settings → System → Single Sign-On** lets CLU take the user from the proxy's headers. You list the proxy's address, name the username and groups headers (Authentik's are the defaults, and the page lists Authelia's and oauth2-proxy's), and map groups to roles. New users can get an account on their first visit.

A few things I was careful about:

- **Only your proxy is trusted.** The headers count only on connections from the addresses you list, judged by the connection itself rather than `X-Forwarded-For`, which anyone can write.
- **You can't lock yourself out by saving.** CLU refuses to switch it on unless the new settings recognise the request you're saving from. If you do get stuck, `CLU_SSO_DISABLED=1` turns it off.
- **Going around the proxy gets you nothing.** There's no session cookie to reuse, and while it's on, a direct request is never treated as the Store Owner.
- **Reader apps and API clients** don't go through the proxy's login, so give them an API token.

It's off until you turn it on. Everything is on the new [Single Sign-On](../../features/users/single-sign-on.md) page.

***

### Settings, Reorganized

The Settings page had grown to nine tabs and about 35 sections, and the tab names no longer matched what was in them. Finding the timezone meant knowing it lived under System and Performance.

<!-- TODO: screenshot — the Settings sidebar (assets/settings/app-settings.png) -->

It's now a **sidebar**, grouped like the Guided Setup: **Library**, **Files**, **Downloads**, **Integrations**, **Appearance** and **System**. There's a search box at the top. One section shows at a time, and its name is in the address, so `/config#naming` takes you straight to Naming and Rename.

**Every section saves on its own.** The old tabs saved every field on the tab at once, which meant a save could quietly reset a setting you never touched. A section's Save now sends only its own settings, and a dot on the sidebar shows which sections have unsaved changes.

Old bookmarks still work, and **Run Guided Setup**, **Import from Mylar3** and **Restart App** are in the page's **More** menu. The [Settings overview](../../features/app-settings/index.md) has a map of where everything went.

***

### Moving Files on a Phone

The File Manager's multi-select was Ctrl- and Shift-click, and moving was drag-and-drop. Neither works with a thumb.

There's now a **Select** button in the header. Turn it on, tap the files you want (folders get a checkbox), open the target folder in the other panel, and tap **To Destination** or **To Source** on the selection bar. The moves go through the same queue as a drag. The buttons work on a desktop too. See [Move](../../features/file-management/move.md#selecting-and-moving-on-a-phone-or-tablet).

***

### Also in v7.6

- **GetComics split posts.** Some posts put two downloads in paragraph blocks instead of a list, and CLU read them as one download, so a wanted #100 kept downloading the #96 file. CLU now splits those posts and picks the block that holds your issue.

***

### Notes for Upgraders

- **OPDS entries were renamed.** In your reader app, **Browse** is now **Folders** and **Reading List** is now **Want to Read**. You may need to refresh the catalog.
- **OPDS marks issues read** by default. Turn it off under **Settings → Integrations → API and OPDS** if you'd rather it didn't.
- **Summaries fill in over time.** After upgrading, CLU re-reads the ComicInfo of every tagged CBZ in the background, at the lowest priority, to add summaries to OPDS entries.
- **Your health score may drop a little.** As the scan collects page evidence, it finds tagged-and-untagged pairs it couldn't see before, and they count like exact duplicates.
- **Old Settings links still work.** Links to the old tabs open the section that took over their settings.
- Database changes are applied automatically on first start.

That's v7.6: your library in the reader app you like, duplicates you can trust before you trash them, one login instead of two, and a Settings page you can find things in. Feedback is welcome via Discord or GitHub.

Previous release: [v7.0 - Guided Setup, Problem Files, & a Settings Overhaul](https://clucomics.org/blog/2026/10/27/v70---guided-setup-problem-files--a-settings-overhaul/)
