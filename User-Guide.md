# User Guide

## Opening a file

Use **File → Open** (Ctrl+O), or pass the file on the command line: `poreviewstudio file.po`. Only UTF-8 files are
supported.

The window has three parts:

- **The entry list** at the top, with the source, the translation, its state (Translated, Fuzzy or Untranslated) and
  the number of issues. Click a column header to sort.
- **The editors** below it: the source on top (read-only) and the translation underneath. Entries with plural forms
  show one tab per form.
- **The side panel** with three tabs: Issues, Glossary and Translation Memory. Each tab shows a count for the
  selected entry.

![Main window](images/main-window.png)

## Editing

Type in the translation editor. Checks run again a moment after you stop typing, and the issue count updates.
**File → Save** (Ctrl+S) writes the file. Entries you did not change are written back exactly as they were, so a
diff shows only your edits.

If you close the window or open another file with unsaved changes, you are asked whether to save, discard or
cancel.

## Fuzzy entries

**Edit → Mark as Fuzzy** (Ctrl+U) adds or removes the `fuzzy` flag on the selected entry.

## Showing only problems

**View → Show Only Entries with Issues** hides every entry without an issue.

## Batch fixes

The **Tools** menu has two fixes that change every entry in the file at once:

- **Replace Arabic and Urdu Letters** replaces letters that have exactly one correct form in the file's language,
  for example Arabic ك with Urdu ک.
- **Remove Stray Direction Marks** removes right-to-left, left-to-right and Arabic letter marks that the source
  does not have.

Review the result, then save.
