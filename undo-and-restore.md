---
layout: default
title: Undo and Restore
nav_order: 5
---

# Undo and Restore

## Undo the last operation

**Undo last change** reverses the most recent operation. For example, it can return a folder to the color it had before your latest Apply.

Undo relies on recovery history. Clearing the app's local data removes that history.

## Restore the original folder icon

Select the folders and choose **Restore previous icon** to restore their original icon settings. A restore can itself be undone while its recovery information is available.

The app checks for conflicting external changes rather than silently replacing them. If a folder was changed by another tool, read the reported message before trying again.

## Keep recovery files safe

Styled folders contain a hidden `.folder-color-icon` directory with generated icon files and recovery metadata. Keep it with the folder when moving or copying the folder.

Use **Restore previous icon** before removing that hidden directory. Deleting it while its icon is active can break the icon and remove recovery information.

Removing a folder from the styled-folder list does not remove its icon assets or earlier recovery records. See the [Privacy Policy](privacy.html) for local storage details.
