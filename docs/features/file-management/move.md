---
description: Move files and directories within your comic library using drag-and-drop, or tap-to-select and Move buttons on a phone.
---

# Move

![Files Manager](../../assets/file/files.png){: .center-image }
/// caption
Dual-Pane File Manager Interface
///

When the File Manager loads, it displays a dual-pane view of your storage directory in both the **Source** (left) and **Destination** (right) panels.

## Moving Files and Directories

The dual-pane interface allows drag-and-drop transfers in either direction (Source $\rightarrow$ Destination or Destination $\rightarrow$ Source).

### Moving Files

![Move Files](../../assets/file/move.png){: .center-image }

Navigate to the target file in one panel, then click and drag it to the desired directory in the opposing panel.

### Moving Directories

Navigate to the directory you wish to move, then click and drag it into its new parent folder in the opposite panel.

![Moving a Directory](../../assets/file/move_dir.png){: .center-image }

When moving large directories or high volumes of files, progress is reported live in the top navigation bar's **Action Items** indicator, allowing you to navigate away while the transfer completes in the background.

![Move Progress](../../assets/file/moving.png){: .center-image }

## Multi-Item Selection

You can select multiple files or directories simultaneously:

- Hold **SHIFT** while clicking to select a contiguous range of items.
- Hold **CTRL** (or **CMD** on macOS) while clicking to toggle individual items.

![Multiple File Selection](../../assets/file/multiple.png){: .center-image }

Once items are selected, you can drag the entire group to a new location at once.

## Selecting and Moving on a Phone or Tablet

!!! info "New in v7.6"

A touch screen has no **SHIFT**, **CTRL** or drag-and-drop, so the File Manager has a **Select** mode and **Move** buttons.

<!-- TODO: screenshot — File Manager on a phone with Select on and the To Source / To Destination buttons (assets/file/mobile-select.png) -->

1. Tap **Select** <i class="bi bi-check2-square"></i> in the page header. Every file and folder row now shows a checkbox.
2. Tap the files you want to move to select them. To select a folder, tap its checkbox: tapping the folder row itself still opens it, so you can keep browsing while you select.
3. In the other panel, open the folder you want to move them into.
4. On the selection bar, tap **To Destination** <i class="bi bi-arrow-right-square"></i> or **To Source** <i class="bi bi-arrow-left-square"></i>. The items move into the folder the *other* panel is showing.
5. Tap **Done** to leave Select mode and clear the selection.

The Move buttons use the same queue as drag-and-drop, so progress shows in **Action Items** the same way. They're greyed out, with a tooltip saying why, when there is nothing to move: the items are already in that folder, the other panel is showing **Recent Files** or the **Trash**, or a folder would be moved into itself. To bring something back from the Trash, use **Restore**.

The buttons work on a desktop too, if you'd rather click than drag.

## Create Folder from Files

When multiple comic files are selected, right-click to open the context menu and choose **Create Folder with Selection**:

![Right-click multiple files to see options](../../assets/file/right-click.png){: .center-image }

- **Automatic series detection**: If all selected files share an identical detected series name, the new folder automatically defaults to that series title.
- **Custom folder name**: If selected files originate from different series or lack common naming, a prompt asks you to enter the desired folder name.

![Enter Folder Name](../../assets/file/name-folder.png){: .center-image }

Click **Create Folder** to create the directory and automatically move the selected files into it.
