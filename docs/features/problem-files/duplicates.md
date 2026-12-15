---
description: Review duplicate comics found by the library health scan, keep one copy and trash the rest
---

# Duplicates

!!! info "New in v6.8, verified in v7.6"
    The **Duplicate Files** page is new in **v6.8**. In **v7.6** it checks likely groups against each file's pages and cover, and adds a **Same pages** tier.

The [library health scan](index.md#library-health-scan) groups copies of the same comic. The **Duplicate Files** page is where you review those groups: pick the copy to keep, and send the rest to the [trash](../file-management/delete.md).

Find it from [Problem Files](index.md) with the **Review duplicates** button, or from the Library Health in [Guided Setup](../../getting-started/guided-setup.md#library-health).

!!! warning "Store Owner only"
    Like Problem Files, the Duplicates page is [Store Owner](../users/roles.md) only.

<!-- TODO: screenshot — the Duplicate Files page with an exact and a likely group (assets/settings/duplicates.png) -->

## Exact, same-pages and likely groups

| Group | Why it's grouped | How sure |
| --- | --- | --- |
| **Exact** | *Identical files (same content hash).* The files are byte-for-byte identical. | Certain. |
| **Same pages** | Every page image in the files is identical, even though the files themselves differ. *(New in v7.6.)* | Treated as certain. |
| **Likely** | *Tagged as the same series, issue and year, with matching file names*, or *same name in one folder, apart from a copy marker* (`Comic (1).cbz` next to `Comic.cbz`). | Verified against the pages and cover where it can be. See below. |

Each group shows how much space you'd get back by keeping one copy.

!!! info "Only checked files can be exact duplicates"
    The scan works through the library a batch at a time, and a file can only join an **exact** or **same pages** group once the scan has read it. On a large library the list fills in over several runs. An empty page means *no duplicates among the files checked so far*. The coverage figure on [Problem Files](index.md#library-health-scan) shows how far the scan has got.

### Same pages

Writing `ComicInfo.xml` rewrites the archive, so a tagged copy and an untagged copy of the same comic never share a content hash. If they also have different names or tags, the likely checks don't pair them either. **Same pages** finds them by comparing every page image instead of the whole file.

These groups count toward the score and the space you'd reclaim, just like exact groups, and you resolve or dismiss them the same way. A copy is never listed twice: if a tags or name group already holds the same files, that group stays and reads **Verified** instead.

### How likely groups are verified

!!! info "New in v7.6"

Likely groups used to be built from tags and file names alone, so a wrong tag made a wrong group. Now the health scan records each CBZ's page list and a fingerprint of its cover, and every likely group is checked against them. Each group shows one of:

| Badge | Meaning |
| --- | --- |
| **Verified** | At least one pair of copies shares most of its page images, or has the same cover and nearly the same page count. The line under it says what matched, for example *all 24 pages identical, same cover*. |
| **Not verified** | The evidence doesn't settle it either way, or a copy has none yet. The line says why: not checked by the scan yet, a damaged copy, or a format that can't be compared (CBR and PDF, because the scan only reads inside zip archives). |
| **Same tags, different covers** / **Same name, different covers** | The copies match on tags or name, but their covers clearly differ and they share no pages. This is usually a variant cover or a different book, not a duplicate. |

Groups with different covers are sorted last, nothing in them is pre-selected, and they don't count toward the score, the reclaimable total or the badge.

When a group has three or more copies, each copy is compared with the suggested keeper. A copy whose cover differs is flagged and isn't pre-selected for the trash.

!!! note "Evidence fills in as the scan runs"
    Files the scan had already checked before v7.6 get their page and cover evidence from a light extra pass after each scan batch, so likely groups move from **Not verified** to a verdict over the next few runs. Expect new **Same pages** groups to appear, and the health score to drop a little, as that happens.

## Picking the copy to keep

Each file in a group is listed with its folder, size and modified date, plus badges for **Damaged**, **Tagged** or **No ComicInfo**, and the metadata provider.

CLU pre-selects a keeper, preferring a copy that is, in order:

1. Not damaged
2. Has all the pages of the others (a copy with extra pages wins over one without them) *(new in v7.6)*
3. Tagged with `ComicInfo.xml`
4. A `.cbz`
5. Larger
6. Newer

The group shows the reason for its suggestion. Change the **Keep** button if you'd rather keep a different one.

## Actions

| Action | What it does |
| --- | --- |
| **Compare** | For a pair, a read-only side-by-side view of tags, pages and file details. |
| **Keep selected, trash the rest** | Asks you to confirm, listing what is kept and what is trashed, then moves the others to the trash. You can restore them from there. |
| **Dismiss** | Hides the group **until the next health scan**. It comes back if that scan still finds it. |
| **Not duplicates** | Hides the group **for good**. It comes back only if another copy turns up. |
| **Restore** | Turn on **Show dismissed** to see hidden groups, labelled *Dismissed until next scan* or *Marked not duplicates*, and restore one. |

Nothing is removed unless you choose a copy to keep. Before trashing, CLU checks again that the group hasn't changed. If a new copy has appeared since the page loaded, you get a *Group changed* message: reload and review the group again.

## Related

- [Problem Files](index.md): the health scan, coverage and damaged files.
- [Delete](../file-management/delete.md): how the trash works.
