# Focus File Manager

[![Version](https://img.shields.io/github/v/release/yuri55448/Focus-File-Manager)](https://github.com/yuri55448/Focus-File-Manager/releases)[![Downloads](https://img.shields.io/github/downloads/yuri55448/Focus-File-Manager/total)](https://github.com/yuri55448/Focus-File-Manager/releases)


**English** | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [Русский](README.ru.md)

An Obsidian file-management plugin that keeps "what you need right now" at hand, instead of making you dig through the folder tree again and again.

- **File manager** and **focus zones**: a focus zone holds shortcuts to files and folders, and you can create several named zones.
- **Five layouts**: file manager, file list manager, dual file manager, focus zone, file manager & focus zone. You can also choose what the left and right areas show.
- **Three management panels**: tag manager, property manager and attachment manager, plus an activity log and a trash.
- **Batch tools**: batch rename, batch create, batch edit YAML, batch add content, merge / split files, move files by tags or YAML, find duplicate / similar files.
- **Automation**: move, copy or back up files automatically (or after asking you), and manage external paths outside the vault (local folders, network drives, NAS, WebDAV).
- **Export**: export HTML pages, Markdown and EPUB.
- **Image editor**: crop, adjust, filters, annotations, stitching, background removal, GIF and more.
- **Tab bar, keyboard operation, Vim-style keys, right-click menu management**.


<div style="
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 8px;
  width: 100%;
  max-width: 100%;
  height: 600px;
">

  <!-- 左側主圖 -->
  <div style="
    min-width: 0;
    min-height: 0;
    overflow: hidden;
  ">
    <img
      src="attachments/Pasted%20image%2020261211115712.png"
      style="
        display: block;
        width: 100%;
        height: 100%;
        object-fit: cover;
        border-radius: 8px;
      "
    >
  </div>

  <!-- 右側小圖 -->
  <div style="
    display: grid;
    grid-template-rows: repeat(3, 1fr);
    gap: 8px;
    min-width: 0;
    min-height: 0;
  ">
    <img
      src="attachments/SnowAir_2026-12-11_12-03-02.png"
      style="width:100%;height:100%;object-fit:cover;border-radius:8px;"
    >
    <img
      src="attachments/SnowAir_2026-12-11_12-03-05.png"
      style="width:100%;height:100%;object-fit:cover;border-radius:8px;"
    >
    <img
      src="attachments/SnowAir_2026-12-11_12-03-11.png"
      style="width:100%;height:100%;object-fit:cover;border-radius:8px;"
    >
  </div>

</div>

<video width="100%" controls>
  <source src="attachments/SnowAir_Video_2026-12-11_12-40-32_00-00_01-24.mp4" type="video/mp4">
</video>

## Overview

```mermaid
flowchart LR
    subgraph Toolbar
        T1["Layout button<br/>(cycle or separate)"]
        T2["Tag manager"]
        T3["Property manager"]
        T4["Attachment manager"]
        T5["Activity log / trash"]
        T6["Plugin settings"]
    end
    subgraph LeftArea["Left area (default)"]
        L1["File manager"]
        L2["File list manager"]
        L3["Tag / property / attachment manager"]
    end
    subgraph RightArea["Right area (default)"]
        R1["Focus zone"]
        R2["Second file manager"]
    end
    T1 --> L1
    T1 --> L2
    T1 --> R1
    T2 --> L3
    T3 --> L3
    T4 --> L3
    T5 --> LOG["Activity log window<br/>Records / Messages / Trash"]
    L1 -- drag to add --> R1
    L1 -- right-click batch tools --> BATCH["Batch rename / YAML / move / export…"]
    AUTO["Automation rules"] --> LOG
```

## Changelog

### 3.0.0

This version adds a large number of features on top of 2.1.0 and fixes or tidies up several older problems. The list below is grouped by topic; see "Features" and "How to" for details.

**Layouts and interface**
- **Five layouts**: file manager, file list manager, dual file manager, focus zone, file manager & focus zone. The toolbar can switch between them with one **cycle button** (you choose which layouts it cycles through and in what order), or use separate buttons.
- Setting "File manager area style": **Cycle** (default) or **Custom areas** — two fixed areas (left and right), each with a drop-down on top to choose file manager, folder tree, file list, second file manager, focus zone, tags, properties or attachments.
- **File list manager**: the left side shows only the folder tree plus pinned / bookmarked folders; the right side shows the files of the clicked folder.
- **Dual file manager**: two file managers side by side. Dragging between them moves; hold Shift to copy.
- The divider between two areas can **expand on hover**: one area collapses to a thin strip and expands when the pointer touches it; the width is remembered.
- A **search box** above the file manager supports `tag:` `file:` `path:` `ext:` `content:`, plus `/path` and `//locate in the whole vault`.
- Folders expand with an **animation** (vertical slide, cascade, fade, zoom, slide from left, fold); duration, easing and row delay are adjustable.
- Indent guides have a new "**Follow theme**" mode (default): indentation and lines are drawn entirely by the theme or Obsidian. A "Tree lines" template (`│ ├── └──`) was added.
- The indentation, selection box range and expand-symbol position of tree rows now use the same structure as Obsidian's native file explorer, so themes (for example the gear symbols of a steampunk theme) apply directly.

**Display and markers**
- "**Element appearance**": file name, folder name, file info, statistics and YAML info each have their own position (after the name, below the name, right end of the row), colour, and behaviour when space runs out (truncate, wrap, shrink to …). The info style can be **plain text** or **boxed**.
- A custom order (drag, or right-click) lets you arrange the elements by row and order.
- **Show YAML properties beside notes**: choose property names and display labels, and include or exclude paths.
- **Focus path**: only the path of the current note and its linked notes stays normal, everything else is dimmed; it can follow the current note automatically.
- **File icons by type** (images, video, audio, PDF, code, archives, Office…), and icons for single extensions.
- The open icon can "float over the file" or "follow the file info order".
- **Highlight backgrounds & frames**: background highlight after new items (right-click create, batch create and export all apply), a frame for the selected window, and a frame and background for selected items — each with a switch and a colour; an empty colour follows the theme.
- Every colour setting comes with a **colour picker**: HEX / RGB input, common colours, custom colours and a screen eyedropper.

**Attachment manager (new)**
- The new "Attachment manager" lists every non-Markdown file in the vault, grouped **by path** or by **custom categories**, with four views (details, thumbnail + details, images side by side, single-column images), type filters, search and column selection.
- Every attachment can have **tags**, a **description** and **categories**. These live only in the plugin data and never modify the file.
- When moving attachments you can choose whether to **update links in notes**; name conflicts can ask, add a number, overwrite or keep both.

**Activity log and trash (new)**
- Activity log: records creating, modifying, moving, renaming, deleting and backing up files; for text files you can **compare the changes**; searchable, sortable and exportable.
- "Messages" tab: collects the actions that semi-automatic rules are waiting for you to confirm.
- **Trash** (`.trash`): preview, restore, delete permanently, empty, search (`before:` `after:` `larger:` `smaller:`), or open the folder in your system file manager.

**Automation and external paths (new)**
- **Automation**: "Move" rules (move, copy or both, with several destinations) and "Backup" rules; choose semi-automatic (ask first) or fully automatic, and restrict to certain weekdays and times.
- **External paths**: show folders outside the vault in the file manager — local folders, drives, network shares (IP / UNC), NAS, WebDAV. Each path has read / modify / write / delete permissions, and the password can be stored as plain text, encrypted, or asked every time.

**Export**
- **Export HTML**: separate or combined export; seven theme styles (simple, basic, GitHub-like, steampunk, three of which come in "sidebar + content" and "sidebar + content switch" variants); navigation bar, full-text search, content-language switch, light / dark / auto theme with a switching animation, image lightbox, embedded attachments.
- **Export MD/EPUB**: export Markdown or EPUB (with an optional cover image that you can move and zoom to fit the recommended size).

**Batch and file tools**
- **Merge / split files**: merging supports ordering, preview and editing the result; splitting works by heading level or a custom separator line, and every part can be previewed and edited separately.
- **Batch add content**: add content at the start, end, under a heading, after a given line and more; supports variables and Templater.
- **Custom copy**: copy paths and names in a format of your choice (absolute path, relative path, tree, indented tree).
- **Custom structure**: paste a tree, an indented list or a list of paths and create a whole set of folders and files at once.
- **Find duplicate / similar files**: identical content, same or similar names, similar text, similar images, similar video / audio; mark an original path, compare in a preview, delete or move.
- "**Open with another app…**", **dragging files or folders in from the system**, and **dragging into a note inserts a link** (the format can be set per file type).
- "**Move to a position…**": pick the position in a preview list; searchable, with arrow-key support.

**Image editor (new)**
- Edit one or several images: crop, rotate and flip, adjustments, filters, text and shape annotations, numbered markers, mosaic and pixelate, watermark, background removal (including AI), stitching and splitting, compositing and stacking, GIF creation; save as a new file or overwrite the original.

**Tab bar (new)**
- Place the tab bar at the top, bottom, left or right; the side positions can show icons only. Includes frame colours when the notes area is split, a new-tab page, new-tab position, tab-closing behaviour, and **hover-to-show** for the tab bar and the title bar.
- A "**Tab manager**" window: search, multi-select, pin, bookmark, split, move to a new window, close other tabs.

**Keyboard operation and right-click menu management**
- Keyboard operation: focus the file manager, switch blocks (Tab / Shift+Tab), switch panels, close the top window, plus a yazi-like key mode.
- Right-click menu management: the file manager, tag manager, property manager and attachment manager each have **their own** menu settings; items are numbered; settings can be exported / imported; the "Move to a position" list is shown as a preview.

**Improvements and cleanup**
- The settings page is split into ten categories: General, Display & markers, Tab bar, Appearance, Right-click menu, Keyboard operation, Batch & templates, Export HTML, Automation, External paths.
- Options that depend on another switch are indented with a coloured line, and greyed out and uneditable while the switch is off.
- Removed leftover code and old translations of the discontinued "tab stacks" feature, unified the Traditional Chinese wording, and filled in the missing Traditional Chinese, Simplified Chinese and Japanese translations.
- The separator in "Move to a position" is now drawn as a single line, like on the settings page.
- The image editor asks for confirmation before deleting a custom collage template.
- In the search box, **Tab** now moves from the box to the result list (then use `j` / `k`), instead of being taken by "switch to the next block".

**Fixes**
- Fixed **misaligned indent guides** in the file manager (now aligned with Obsidian's native explorer).
- Fixed the display being **wrong when switching between file manager / tag manager / property manager**, and the layout turning into "file manager & focus zone" after switching away from the focus zone.
- Fixed other layouts staying blank after cycling the layout, until Obsidian was restarted.

### 2.1.0

This version reworked batch rename, added Vim-style keys, right-click submenus and movable windows, and split the settings page into categories so that it no longer renders everything at once.

**Batch rename and batch create**
- "Presets" were renamed to **templates**; no template is used by default, and old presets are converted automatically.
- New **edit formats**: name format / numbering, remove name format / numbering, change case, characters / strings (replace, delete, move), list replace. Steps can be stacked: "Convert" adds a step, "Apply" actually renames.
- The preview below **updates live** while you adjust parameters (even settings that are not converted yet, with a hint).
- Numbering supports start value, step (can count down), zero padding, numbers to skip, cyclic skipping (`1 3 5 7`), letter sequences (`a b c`, `Z Y X`), grouped styles (`A1 A2 A3 B1 B2 B3`), Chinese numerals (`一二三`, `壹貳參`), time and folder name.
- The name format can go at the start, at the end, or before / after / between the Nth characters, counting from the end if you like.
- Remove formats can strip leading / trailing numbers, dates, times, text in brackets and extra spaces; custom patterns and characters / strings have **common formats** you can click to fill in.
- Every file has a **check box**, with select all, none and invert, and an input for several words followed by "Confirm" to check files whose names contain them.
- **Batch create** now names first and creates afterwards.

**Paste, create and move**
- With manual sorting, pasting after selecting an item can place the files **above or below** it.
- New right-click entries "**Create here** note / folder / Base / canvas / template daily note" and "Batch create here…".
- Right-click "**Quick move up / down…**": move the selected items above or below a chosen item.
- Pinned items can also swap places with each other.

**Right-click menu**
- **Submenus**: custom name and icon, nested to several levels, enabled or disabled individually.
- "Right-click menu" management lists items **built into Obsidian** and **added by other plugins**.
- Removed "Create other file types by right-click": items added by other plugins (Excalidraw, Templater…) now appear automatically.
- "Copy full path" was renamed "**Copy device path**".

**Vim-style keys and shortcuts**
- The file manager, tag manager and property manager can be used with Vim-style keys; follow Obsidian's Vim setting, and `.obsidian.vimrc` can be read.
- New commands: focus the file manager / focus the note editor / switch focus between the two.
- Setting "Key to open the right-click menu" (default `Alt+M`).

**Other**
- Big dialogs became **movable floating windows**.
- Name sorting supports **Chinese numerals**.
- New **＋** on the toolbar (open in a tab), setting "When closing a tab", "Last modified".
- The settings page is split into categories and only builds the current one.

**Fixes**
- Fixed right-click "Paste" and "Create here" doing nothing when they asked whether to go above or below.
- Fixed the numbering options still showing after `{n}` was removed from a batch-rename format.

### 2.0.0

This version added tag and property tools, batch processing and more sorting / menu settings.

- **Tag manager** and **property manager**: manage all tags and properties of the vault (sorting, nesting, search, rename, merge, delete, folders, remove duplicate tags, batch type change…).
- **Batch edit YAML**, **batch create**, **list replace** for batch rename, **move files by tags**, **move files by YAML**, **copy names**.
- **Right-click menu management**, **sort this folder…**, **folder position**, **hide / exclude files**, tab right-click "Locate in Focus File Manager".
- Fix: the open icon was still forced on after turning "Show open icon" off.
- Removed the "Refresh" button from the toolbar (open markers update automatically).

### 1.0.0

First release: file manager and focus zones, batch rename, manual sorting, open markers and bookmark sync, theme compatibility, indent guides, multiple languages.

## Features

### Layouts and views
- **Five layouts**

| Layout                    | Content                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| File manager              | Only the file manager                                                                                               |
| File list manager         | Left: folder tree + pinned / bookmarked folders. Right: the files of the clicked folder (files only, no subfolders) |
| Dual file manager         | Two file managers side by side; drag between them to move, hold Shift to copy                                       |
| Focus zone                | Only the focus zone                                                                                                 |
| File manager & focus zone | Both side by side                                                                                                   |

- **File manager area style** (setting): "Cycle" lets the toolbar button switch between these layouts; "Custom areas" fixes two areas, and the drop-down above each one chooses file manager, folder tree, file list, second file manager, focus zone, tags, properties or attachments.
- **Click to switch panel**: which layouts the cycle button goes through, and in what order, can be ticked and arranged (only used when the top button is "Cycle button (merged)").
- **Hover-expand divider** (when using two areas): one area collapses to a thin strip; moving the pointer onto it expands it over the other area. Drag the edge of the expanded area to resize; the width is remembered. The normal divider can also be dragged (double-click to reset).
- Open in the left sidebar or in the main area; it can open in the left sidebar automatically when the plugin is enabled. The top buttons can be text, icons or both.
- Two file-manager styles: **tree** (expandable folders) and **computer-like** (path bar on top, back / forward / up, clickable path segments, right-click to copy the path, mouse back / forward buttons, Alt+←/→, Backspace).
- A **search box** can be shown above the file manager, file list, dual file manager and focus zone (see "Search").
- The **＋** at the right of the first toolbar row opens the file manager in a new tab (hidden when it is already in the main area).
- The settings page has ten categories; the search box at the top searches all of them, and typing `#` lists every section for quick jumping. Options that depend on another switch are indented with a coloured line and greyed out while the switch is off.

### Search
The search box above the file manager understands the following syntax (several words must all match; put `-` before a word to exclude it):

| Syntax | Meaning |
| --- | --- |
| `keyword` | Fuzzy match on file / folder names |
| `"exact phrase"` | Put words in quotes to match them as one phrase |
| `file:` `path:` | Name contains / the whole path contains |
| `ext:png,jpg` | Extension (several separated by commas) |
| `tag:project` | Notes with this tag (sub-tags included) |
| `content:` | Search inside text files (can be slow in big vaults) |
| `/Projects/2026/` | Path mode: browse by path, lists the folder's contents, Tab completes |
| `//proj notes` | Locate anywhere: fuzzy search the whole vault by path, Enter shows it in the list |
| `-tag:draft` | Exclude |

**Tab** moves to the result list (then use `j` `k`), Shift or Ctrl+Enter opens in a new tab, Esc closes the results (press again to leave the box).

### Focus zones
- Create several named focus zones (tabs); rename, delete and reorder them.
- Add with right-click "Add to focus zone…" or by dragging from the file manager; remove with right-click or by dragging back to the file manager.
- Folders can "include all sublevels" or "only the current level".
- **Temporary folders**: virtual folders that exist only in a focus zone, for organising shortcuts without creating real folders.

### Selecting, copying and moving
- Ctrl / Shift multi-select, select all, copy / cut / paste (shortcuts or right-click), **across vaults** on desktop; copy the relative path, device path or **names** (batch, one per line).
- **Custom copy…**: choose the copy format — absolute path, relative path, tree structure, indented tree structure; with indent width and an optional "/" after folder names.
- Selection mode: on desktop use right-click "Enter selection mode"; on mobile **swipe right** to enter, then tap more items, or swipe right on a lower item to select everything in between.
- Drag to move. The **cross-level move** switch limits dragging to the same level; when it is off, the other levels are dimmed while dragging.
- Double-click (or F2) to rename.
- **Paste position**: with manual sorting, files can be pasted above or below the selected item (setting "When pasting": below / above / ask).
- **Quick move up / down…**, **Move to a position…**: choose the position in a preview list, searchable, with arrow keys and "To the top / Up one / Down one / To the bottom".
- **Dragging files or folders in from the system** (setting, off by default): drag items from your system file explorer onto the file manager and choose to move or copy them into the vault.
- **Dragging into a note inserts a link**: from the file manager or attachment manager into the editor; notes and files insert `[name](path)`, images insert `![name](path)`. The link format for each type (image, video, audio, note, PDF, other) can be customised, or follow Obsidian's link settings.

### Batch processing
- **Batch rename**: stack several steps, the preview updates live, "Convert" adds the step and only "Apply" really renames.
  - Five edit formats: name format / numbering, remove name format / numbering, change case, characters / strings (replace, delete, move), list replace.
  - Name format tokens: `{n}` number, `{a}` / `{A}` letters, `{name}` current name, `{i}` order, `{time}` time, `{folder}` folder name, `{ext}` extension; groups use `{n1}` `{n2}` `{a1}` `{A1}` `{a2}` `{A2}`.
  - Numbering: start value (number, letter or Chinese numeral), step, zero padding, skipped numbers, cyclic skipping, group size, number style (auto / Arabic / 一二三 / 壹貳參). Time can be now, creation time or modification time.
  - A check box before every file; save a set of steps as a **template**; right-click a folder to batch rename the files inside it.
- **Batch create**: choose the type (note, folder, template daily note, Base, canvas…), the count and names; name them in the preview first, then "Create". The limit per run is 10 by default and can be raised to 50.
- **Custom structure…**: paste a tree (`├── └── │`), an indented list (spaces / tabs), or a list of relative or absolute paths. It is checked while you type and shows how many folders and files will be created; a trailing `/` marks a folder, no extension means `.md`, and only text types are allowed. For name collisions you can overwrite all (old files go to the trash), skip all or decide one by one.
- **Batch edit YAML**: add, edit, delete and sort properties for all or some files; date and date-time types, a different value per file, preview (with source comparison) and presets.
- **Batch add content…**: add content to the checked files — at the very start, at the start of the body (after YAML), at the end, under a heading, after a given line number, or after a line containing some text. Variables are available (`{{name}}` `{{filename}}` `{{path}}` `{{folder}}` `{{ext}}` `{{index}}` `{{count}}` `{{date}}` `{{time}}` `{{datetime}}` `{{date:YYYY/MM/DD}}`), **Templater** syntax can be run, each file can have its "own content", and files that already contain the text are skipped. You preview first; nothing is changed directly.
- **Merge / split files…**
  - Merge: order the files (drag ⋮⋮ or ↑↓), choose the separator between files (horizontal rule, blank line, file name as heading…), YAML handling (keep only the first / keep all / remove all), edit the previewed result; originals can be kept or moved to the trash.
  - Split: by heading level, or at lines matching a condition (equals / contains / regex); decide whether the heading line stays, what happens to the text before the first heading, and how files are named; every part can be previewed and edited separately; the original can be kept, replaced by links to the new files, or moved to the trash.
- **Move files by tags / YAML**: see below.
- **Find duplicate / similar files…**: see below.

### Find duplicate / similar files
- Scope: the whole vault, or the selected folders / several paths you add yourself; optionally only some extensions.
- Comparison methods (several can be combined): identical content (size and hash), same or similar names (including "(1)", "copy"), similar text content, similar images, similar video / audio (same length and similar size).
- Results are shown in groups, sortable by space used or by number of files; each group has "Keep this one, mark the others"; with two or more paths you can mark one as the **original path** and treat everything else as duplicates.
- After a side-by-side preview you can delete (to the trash) or move the marked files; at least one file is always kept in every group.

### Tag manager
- Lists all tags with the columns number, status, tag name, tag note, last used and count; column widths can be dragged.
- First-row buttons: sorting (name A→Z / Z→A, last used newest / oldest, manual), show nested tags, expand / collapse all, search, remove duplicate tags, and **＋** to open in a tab.
- **Status (lock)**: a locked tag cannot be renamed, deleted or merged.
- **Tag note**; **last used** is shown with `m` / `h` / `d` / `y`.
- Right-click: create tag, search (include / exclude, several conditions can be collected), copy names (optionally with #), rename, selection mode, merge, delete, lock, folders, expand the notes that use the tag, move up / down / to the upper level / to the lower level.
- **Remove duplicate tags**: finds similar tags by name similarity, lets you pick which one to keep, then merge or delete; the similarity threshold is adjustable.
- The **⌄** beside a tag name expands the notes that use it.

### Property manager
- Lists all properties with number, type icon, name and count; the icon follows the type Obsidian assigned to the property.
- First-row buttons: sorting (name A→Z / Z→A, manual), expand / collapse all, search, and **＋** to open in a tab.
- List-type properties expand to show every value and its use count; right-click a value to rename or delete it (applied to all notes).
- Right-click: property type (batch), rename (batch), delete (batch), selection mode, copy (name / type + name / with values), add values (batch), search, create property, folders, move up / down / upper level / lower level.
- Folders created here are also the categories used when picking vault properties in "Batch edit YAML".

### Attachment manager
The toolbar's "Attachment manager" lists **all non-Markdown files** of the vault.

- **Display mode**: by path (tree) or by custom categories; views are details, thumbnail + details, images side by side, single-column images.
- **Filters**: attachment type (images, video, audio, PDF…; images by default). The settings let you edit the extensions of each type and add your own types.
- **Search**: name, extension (`.png`), tag (`#tag`), description.
- **Columns**: choose which columns to show and their order; the column right-click menu also has "Column format…".
- **Tags, description and categories**: each attachment can have tags, a description and custom categories; they are stored only in the plugin data and never change the file. Categories can have their own name, background colour and text colour.
- Right-click: open in a new tab, open with the system program, show in the file manager, copy link (relative or absolute path), add to / remove from category, edit description and categories, batch rename, edit image, delete (to the trash).
- **Include external paths** (setting): also list attachments inside external paths (local folders only); off by default.
- **Moving attachments** (setting): links in notes can be "updated automatically (default) / ask every time / not updated"; when the destination already has a file of the same name you can ask, add a number, overwrite or keep both. With "Move attachments with the note", an attachment that is still used by other notes is copied instead.
- Preview: images, video, audio and more can be previewed; files that are too large or unsupported suggest opening them with a system program.

<div style="
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-template-rows: repeat(2, 1fr);
  gap: 10px;
  width: 100%;
  height: 500px;
">

  <img src="attachments/SnowAir_2026-12-11_12-52-33.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

  <img src="attachments/SnowAir_2026-12-11_12-52-42.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

  <img src="attachments/SnowAir_2026-12-11_12-52-50.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

  <img src="attachments/SnowAir_2026-12-11_12-53-04.png"
       style="width:100%;height:100%;object-fit:cover;border-radius:8px;">

</div>

### Activity log and trash
Open it with the button to the left of "Plugin settings" on the file manager toolbar. The window has three tabs:

| Tab | Content |
| --- | --- |
| Records | Creating, modifying, moving, renaming, deleting and backing up files. Searchable (name, path, extension, date, time), sortable (newest / oldest first), exportable and clearable; for text files, click **Compare** on a "modified" entry to see the differences. Settings let you switch logging on or off and set the maximum number of entries (500–50000) |
| Messages | Actions that semi-automatic rules are waiting for you to confirm; confirm or ignore one by one, or confirm all / ignore all; unanswered prompts move here after a timeout |
| Trash | Browse `.trash`: preview, restore (to a folder you choose), delete permanently, empty; search syntax `file:` `path:` `ext:` `before:` `after:` `larger:` `smaller:` and `-exclude`; can also open the folder in the system file manager |

> The trash only has content when Obsidian's "Deleted files" setting is the `.trash` folder.

### Automation
Settings → "Automation". There are two rule types: **Move** and **Backup**.

```mermaid
flowchart TD
    A["Periodic check<br/>(interval, time window, weekdays adjustable)"] --> B{"Rule matches?"}
    B -- no --> A
    B -- yes --> C{"Mode"}
    C -- fully automatic --> E["Run the action"]
    C -- semi-automatic --> D["Show a prompt / go to Messages"]
    D -- you confirm --> E
    D -- ignored or timed out --> F["Skip, or move to Messages"]
    E --> G["Write to the activity log"]
    F --> G
```

- **Move rule**: each rule can "move", "copy" or both, and has **several destinations** (only the first "move" really moves; the others count as copies).
  - Type **Notes (YAML properties)**: moves or copies notes when the YAML conditions match. Conditions can use "includes", "=", `> < ≥ ≤` (numbers, dates `2026-12-05`, times `09:30`; relative dates such as `today`, `now+3d`, `today-1w`) and ranges (left ≤ property ≤ right); several conditions can be combined with AND / OR. Each note only gets the first matching rule.
  - Type **Files (can use external paths)**: moves or copies files by name, extension (`jpg, png, *.pdf, report*`) or path, from vault folders or external paths.
  - A destination can "put in a new folder" and can use a name rule (`{name}` `{ext}` `{date}` `{time}` `{datetime}` `{date:YYYYMMDD}` `{seq}` `{prop:property}` `{folder}`); if the destination already has the file you can ask, add a number, overwrite, skip or keep both.
- **Backup rule**: copies files that were modified since the rule was created (or since the last backup) to the backup path; if the backup file already exists you can overwrite or keep both (with a timestamp).
- Every rule has its own: enabled switch, mode (semi-automatic / fully automatic), search paths and excluded paths, check interval (units from months down to milliseconds, minimum 200 ms; **an interval that is too short searches the whole vault again and again and may cause lag**), a restriction to certain times (fixed weekdays, hours, a day of the month), and "only check the note being edited".
- The command "Run automation check now" triggers a check by hand.

### External paths
Settings → "External paths": show locations outside the vault in the file manager (browsable, and operable according to permissions).

- Types: local folder, drive, network share (IP / UNC), NAS, cloud drive (WebDAV). Local / UNC / network drives need the desktop app; WebDAV also works on mobile.
- Every external path can have an account and a **password storage method**: plain text in the plugin data, **encrypted** (the key stays on this device only, not in the vault and not synced), or **ask every time** (kept only in memory, asked again after Obsidian restarts).
- **Permissions**: four icons — read, modify, write, delete. Lit = allowed by the system / server, dark = not allowed, dashed = cannot be determined. You can also switch modify / write / delete off inside this plugin (read-only) to avoid accidents. Move and backup rules respect these permissions.
- "Test connection" checks that the path is valid; opening an external file needs the desktop app, or you can **import into the vault**.

### Export
Right-click selected notes or folders and choose "Export HTML…" or "Export MD/EPUB…".

```mermaid
flowchart LR
    S["Select notes / folders"] --> M{"Export mode"}
    M -- separate --> A["One file per note<br/>folder structure can be kept"]
    M -- combined --> B["Everything in one file<br/>folders become headings"]
    A --> F{"Format"}
    B --> F
    F -- HTML --> H["Theme style + navigation bar + attachments"]
    F -- MD --> MD["Markdown + attachments folder"]
    F -- EPUB --> E["One chapter per note + cover"]
```

- **Export HTML**
  - Theme styles: simple (no sidebar, no navigation bar), basic, GitHub-like, steampunk; the last three each come as "sidebar + content" (everything shown continuously) and "sidebar + content switch" (one note at a time). A style can be copied and customised (built-in styles use CSS variables such as `--bg`, `--fg`, `--accent`).
  - Page features (depending on the style): navigation bar, full-text search (with previous / next result, jump by number, highlighting of matches), content-language switch (notes with the same name and a language suffix such as `name.zh-TW.md` and `name.en.md` become one note), light / dark / auto theme with a switching animation, sidebar button position (including free dragging), closing the sidebar when the content is tapped, an image lightbox (wheel or pinch zoom), toggles for tree lines and icon style in the table of contents.
  - Exported attachments: images, video and audio can be **embedded** (converted to base64, so the HTML works alone); attachments that are not exported stay as clickable links. Links to notes outside the export can show "this file is not part of the export" or link to the original file; linked notes can also be exported together.
  - With combined export: folders can become headings, or overview pages (clicking a folder in the sidebar shows all of its notes).
- **Export MD/EPUB**
  - Markdown: separate export can keep the folder structure; with combined export you can keep each note's YAML properties (otherwise removed). Images, video, audio and other files used can be copied into an attachments folder and links rewritten.
  - EPUB: each note becomes a chapter (images are included, video and audio are not); separate export = one book per note, combined export = one book for everything. You can set the author and a **cover image** (recommended size 1600 × 2560 px, ratio 5:8, at least 625 × 1000 px; after choosing an image you can move, zoom and rotate it).
- Settings: default output folder, whether to open after exporting, what to do when the file exists, and whether new items are highlighted after export.

![SnowAir_Video_2026-12-11_13-15-48.mp4](attachments/SnowAir_Video_2026-12-11_13-15-48.mp4)

### Image editor
Right-click "Edit image" in the attachment manager or file manager. Several images can be loaded at once; most edits apply to all checked images.

| Category | Tools |
| --- | --- |
| Transform | Crop (rectangle, ellipse, custom polygon, **reverse crop**, same size but different positions), rotate and flip, resize, extend canvas |
| Adjust | Brightness, contrast, exposure, temperature, tint, hue, saturation, lightness, colour channels, colorize, replace colour |
| Effects | Blur, mosaic, pixelate, symmetric mirror, colour reduction (dithering) and more |
| Annotate | Brush, highlighter, eraser, text, arrows and shapes, **numbered markers** (renumber in order), watermark, border |
| Background | **Background removal**: colour / edge detection, AI models (U²-Netp, Silueta, IS-Net, or a custom `.onnx`) |
| Stitch and split | Horizontal / vertical stitching, grid, **custom layout** (draw cells on the preview, rectangles and many other shapes), split into tiles |
| Composite and stack | Layer blend modes, layer position and order, automatic canvas growth |
| Output | Save the current or the checked images, overwrite the original or save as new, format and quality, **target size (KB)**, reduced-colour PNG-8, **create GIF**, copy to clipboard |

- Transform operations first show a "not yet converted" preview and only take effect when applied; undo and redo are available. For stitching, compositing and splitting the preview **updates live** while you change settings.
- A custom collage can be saved as a template; delete it with the ✕ at the top right of its thumbnail (you are asked to confirm first).
- **AI background removal needs the network**: the first use downloads the model and the ONNX runtime, which are cached afterwards and work offline; desktop only.

<!-- 📷 Suggested image: the image editor main screen (toolbar + preview + image strip below); a before / after of background removal -->
<!-- 🎬 Suggested video / GIF: custom collage — drawing cells on the preview and filling images; numbered markers and "Renumber in order" -->

### Tab bar and tab manager
Settings → "Tab bar".

- **Position**: top, bottom, left or right; the side positions can show icons only, without titles, and their width is adjustable.
- **Frames when the notes area is split**: one frame colour per pane (pane 1 uses colour 1, pane 2 colour 2; colours repeat when there are more panes). The side tab bar can be divided evenly per pane, and each segment uses the same frame colour as its pane.
- **New tabs**: a new empty tab can show Obsidian's default or a note you choose; where new and duplicated tabs are placed can be set; it can apply only to tabs opened by this plugin's menu or to all new tabs.
- **Closing a tab**: go back to the last used tab, the left or the right tab, or keep Obsidian's default.
- Show the path below the tab bar (the folder path before the note title): click to locate, double-click to rename.
- **Hover-to-show**: the tab bar and the title bar below it (back / forward, title and path) can hide automatically and slide out when the pointer reaches the edge; choose "Float over the content" or "Push the content down", and set the delay before hiding.
- Tab bar background colour (empty = Obsidian's default sidebar colour), up / down scroll buttons and wheel scrolling, and buttons to toggle the left and right sidebars.
- The **Tab manager** window: search tab titles; select all / none; pin, bookmark (with Obsidian's Bookmarks core plugin), split right / down, move to a new window, close selected / other / right tabs, locate in the file manager; each tab can be moved to the top / bottom / a given number, and its loaded / unloaded status is shown.

### Sorting
- Default (Obsidian), manual, name A→Z / Z→A, modified time newest / oldest, created time newest / oldest. Name sorting understands **Chinese numerals** (`第二章` comes before `第十章`).
- **Folder position**: at the top, at the bottom, or mixed by name together with files of the same prefix.
- Manual sorting: move up, down, to the upper level, to the lower level, pin, drag to sort, and reset (with a confirmation). "Sort this folder…" rearranges by name or time and can include all subfolders.

### Displayed information
- Folders: number of files (counted extensions are configurable, can be recursive) and number of subfolders; files: extension, created time, size; plus chosen **YAML properties**.
- **Element appearance**: each element (file name, folder name, file info, statistics, YAML info) has a position (after the name, below the name, right end of the row), a colour, and a behaviour when space runs out (leave as is, shrink to …, wrap to the next line). "Info style" can be plain text or boxed.
- **Custom order**: drag items, or right-click them, to arrange the order; row 1 is on the same line as the file name, other rows are below it. In this mode the per-element "Position" settings are not used.
- Name display: truncate with …, show in full and wrap, or show in full without wrapping (scroll horizontally); text size follows Obsidian by default.
- The size format can be automatic units or custom units / decimals / base.
- Hover shows modified and created time; right-click "Properties…" shows size, times and folder totals, with a copy button on each row.
- **Focus the current note's path**: only the path of the current note stays normal, everything else is dimmed; optionally keep the paths of notes that link to / from the current note. It can "follow the note's location automatically" (on by default, also in the button's menu); the button sits to the left of the activity log button.

### Opening files
- Single click opens; you can turn it off and use the open icon beside the file instead.
- Open in the current tab or a new tab; right-click offers open, open in a new tab to the right, open to the right (split), open in a new window, show in folder, **Open with another app…** (desktop).
- Clicking a folder can only select it, with expand / collapse only on the arrow (setting). "Expand all / collapse all" can be merged into one cycle button, with an exclusion list.
- **Locate from a tab**: tab right-click → "Locate in Focus File Manager"; or click the file name below the tab bar to locate it (double-click to rename).
- When the file manager opens, and every time you switch notes, it can scroll and expand to the current note automatically (on by default).

### Markers and highlights
- Open markers: one for the file being shown and one for files in background tabs; symbol, icon or emoji and colour are customisable; the open icon can "float over the file" or "follow the file info order".
- Pin markers, and **Obsidian bookmark sync**.
- **Highlight backgrounds & frames** (Settings → General):

| Item                                                                                  | Default |
| ------------------------------------------------------------------------------------- | ------- |
| Background highlight after new items (right-click create, batch create, after export) | On      |
| Frame for the selected window (file manager, right-click menu, dialogs)               | Off     |
| Frame for selected items                                                              | Off     |
| Background for selected items                                                         | On      |
  Each item has a colour setting; an empty colour follows the theme accent, and the colour setting is greyed out while its switch is off.

### Creating files
- Right-click "**Create here**": note, folder, Base, canvas, template daily note, plus "Batch create here…" and "Custom structure…". On a folder it creates inside it; with manual sorting on a file it can create above or below it. New items can be located automatically.
- Template daily notes: several template paths (files or folders) and a file-name format can be set.
- "New…" items added by other plugins (for example Excalidraw) appear in the right-click menu automatically.

### Hide / exclude files
- Right-click "Hide / unhide (exclude)"; the settings let you edit the list directly (names, paths and wildcards).
- The eye button on the toolbar shows or hides excluded items: hidden by default, dimmed when shown. Exclusion only affects the file manager, not focus zones.

### Right-click menu management
Settings → "Right-click menu".

```mermaid
flowchart LR
    A["Choose the menu to edit<br/>file / tag / property / attachment manager"] --> B["List (each item numbered)"]
    B --> C["Switch"]
    B --> D["Change icon"]
    B --> E["Move to a position…"]
    B --> F["Move into a submenu / add a submenu"]
    B --> G["Separator<br/>(a single line; move, remove, add)"]
    B --> H["Export / import JSON"]
```

- The four management areas each have **their own** menu settings.
- Every item can be switched on or off, moved up or down, given another icon, or placed directly with "**Move to a position…**" in a preview list. Separators are drawn as a single line and can be moved, removed and added.
- The list shows items **built into Obsidian** and items **added by other plugins** (the source is marked). Items of other plugins appear after you right-click once, or press "Scan items of other plugins" to find them right away; "Show items added by other plugins" can be switched off.
- **Submenus**: custom name and icon, nested to several levels, enabled individually; when disabled, the items inside return to the original menu; the submenu expands when the pointer rests on it.
- **Export / import menu settings**: save order, switches, icons and submenus as JSON (all four menus together) for backup or sharing.

### Keyboard operation and Vim-style keys
Settings → "Keyboard operation".

- **Focus and block switching**: a shortcut moves the keyboard focus to the file manager (for example `Alt+1`); inside the file manager `Tab` / `Shift+Tab` go to the next / previous block (toolbar, search box, list…); `Shift+1`…`Shift+5` switch panels (file manager, tags, properties, attachments, activity log); focus can be moved to a window opened from the right-click menu, and `Alt+Q` closes the top window (Windows reserves `Win+Q`, so the default is `Alt+Q`). All shortcuts are customisable; leave empty to turn one off.
- **Vim-style keys**: follow Obsidian's Vim setting (default), always on, or off. Default keys:

| Key | Action |
| --- | --- |
| `j` `k` `h` `l`, arrow keys | Down, up, collapse or go to the parent, expand or open |
| `gg` `G`, `3G` | First item, last item, the 3rd item |
| `Ctrl+d` `Ctrl+u` | Half a page down, up |
| `Enter` `t` `s` | Open, open in a new tab, open to the right |
| `zo` `zc` `zR` `zM` | Expand, collapse, expand all, collapse all |
| `v` `V` `Space` `Esc` | Visual mode, select all, mark / unmark the current item, cancel |
| `yy` `dd` `p` `P` | Copy, cut (delete in the tag and property managers), paste, paste above |
| `D` `r` `a` `A` | Delete, rename, new note, new folder |
| `J` `K` | Move down / up in manual sorting |
| `yp` `yn` | Copy the path, copy the name |
| `m` `L` `/` | Merge tags, lock or unlock, search (tag manager) |
| `Ctrl+w w` | Back to the note editor |
| `.` | Open the right-click menu |
| `?` | Show the key help |

  A count can precede a command (`5j`); keys such as `gg` and `dd` are typed in sequence (the waiting time is adjustable). Typing in an input field is never intercepted. "Key mappings" lets you add, remove and restore defaults, and "Record" captures the key you press; `.obsidian.vimrc` can be read too (`nmap` `nnoremap` `map` `noremap` `unmap` `let mapleader`, only key-to-key mappings).
- **yazi-like key mode** (optional): `h j k l` to move, `Space` / `v` to select, `y` copy, `x` cut, `p` paste, `d` delete, `r` rename, `a` create, `m` right-click menu, `/` search, `Tab` switch block, `~` help; works in the file manager, tag, property and attachment panels.
- **Key to open the right-click menu** (default `Alt+M`): opens the right-click menu for the selected items.

### Appearance and themes
- The native Obsidian style classes and tree structure are used, so themes and CSS snippets apply directly; indentation and the expand symbol position come from the theme (setting "Indent guides": follow theme / plugin style / none).
- Expand symbols, folder and file icons (by file type, by extension) can be replaced with an icon name or an emoji; the built-in icon picker has categories, "All" and search.
- Every item can get an icon, text colour, background colour and background opacity, and several appearance templates can be saved.
- Indent guides (plugin style): switch, colour, opacity, thickness, indentation width, built-in templates (including "Tree lines"), custom CSS, export / import.
- Folder expand animation: vertical slide, cascade, fade, zoom, slide from left, fold; each style has its own parameters, and long lists only animate the first rows so big folders stay smooth.
- Colour picker: HEX / RGB / colour-name input, "Common colors" and "Custom colors", and a screen eyedropper.

### Languages
- Built in: English, 繁體中文, 简体中文, 日本語, Deutsch, Русский. The default follows the system language and falls back to English.
- Traditional Chinese is the main maintained language; Simplified Chinese and Japanese are machine translations, German and Russian only translate part of the strings (the rest show English), and all of them may be inaccurate.
- You can export the English template JSON, translate it and import it again; imported languages are listed by file name and can be removed.

## How to

### Switching layouts and panels
1. Click the layout button (the cycle button) on the toolbar to go to the next layout; the "Tag manager", "Property manager" and "Attachment manager" buttons next to it switch the left area, and clicking again returns to the file manager.
2. To keep a management panel in its own tab, click the **＋** at the right of the panel's first row, or use the command "open in a tab…".
3. To decide what the left and right areas show, set "File manager area style" to "Custom areas".

### Organising tags
1. **Rename**: double-click a tag name (or select it and press F2). When you rename a parent tag, its nested tags change with it.
2. **Merge**: select tags → right-click "Merge tags…". Typing an existing tag merges into it; typing a new name renames and merges; then choose what happens to the merged tag in notes: "Replace with the new tag name", "Delete everything" or "Only delete the #".
3. **Delete**: right-click "Delete tags…" and choose "Delete everything" or "Only delete the #".
4. **Search**: right-click "Search (include) / Search (exclude)" jumps to Obsidian's built-in search; to combine several conditions, collect them with "Add search condition" and then press "Run search".
5. **Remove duplicate tags**: press "Remove duplicate tags" in the first row, adjust the similarity threshold, pick one tag to keep in each group, then press "Merge" or "Delete".
6. Locked tags are never changed by the operations above.

### Organising properties
1. Select properties (`Ctrl` / `Shift` for several, or right-click "Enter selection mode") → right-click to change the type, rename, delete, copy or add values in batch.
2. Expand a list-type property and right-click a single value to rename or delete it (all notes are updated).
3. "Create property" creates a property in advance with a type; "Create folder" categorises properties so that "Batch edit YAML" can filter by folder.

### Batch rename
1. Select files (or folders) → right-click "Batch rename…".
2. Choose an operation under "Edit format" and fill in its settings; the preview below shows the result live.
3. Press "Convert" to add this setting to the steps to apply, and add the next step if needed (for example first "Remove name format" to delete the old number, then "Name format / numbering" to add a new one).
4. Use the check box before every row, or select all / none / invert and the keyword box above, to decide which files change this time.
5. When the result is right, press "Apply". A set of steps you use often can be saved with "Save as template".

```mermaid
flowchart LR
    A["Edit format<br/>(one of five)"] -- Convert --> B["Steps to apply<br/>(↑↓, ✎, ✕)"]
    B -- add another step --> A
    B --> C["Preview<br/>(check the files to change)"]
    C -- Apply --> D["Actually rename"]
    B -- Save as template --> T["Template"]
```

### Batch edit YAML
1. Select files (or folders) → right-click "Batch edit YAML…".
2. Switch between "Add property / Edit property / Delete property / Sort properties" at the top and choose the scope.
3. **Add property**: property names can be one per line, or written as `name=value`; choose the value type and what to do when the property already exists (skip, overwrite or merge into a list).
4. **Value scope**: "Follow apply scope" needs the value only once; "Enter each value separately" gives every file its own value.
5. Press "Convert" to put the operation in the "Operations to apply" queue, check the preview or the source comparison on the right, and press "Apply" to actually write.

### Move files by tags / YAML
1. Select files or folders → right-click "Move files by tags…" or "Move files by YAML…".
2. Set include / exclude conditions (date and date-time types can use ranges); the matching files are listed below and can be unchecked.
3. Enter or choose the target path and press "Move"; a missing target path is created, and files with the same name are skipped, not overwritten.

### Setting up an automatic backup
1. Settings → "Automation" → "Add rule", rule type "Backup".
2. Add the source under "Folders / files to back up" (vault or external path), choose the destination under "Save the backups in", and press "Check that this location is valid".
3. Choose the mode (semi-automatic / fully automatic), the check interval, and what to do when the backup file already exists.
4. Check the result in the "Records" tab of the activity log; "Run backup now" runs it by hand.

### Exporting as a web page
1. In the file manager select the notes or folders → right-click "Export HTML…".
2. Choose separate or combined export, the theme style (simple / basic / GitHub-like / steampunk), and whether attachments are embedded or kept as links.
3. Check with "Preview first note", then press "Export".

### Customising the right-click menu
1. Settings → "Right-click menu", and first choose which management area's menu to edit.
2. Each row: switch, change icon, move into a submenu, move to a position, up / down.
3. Press "Add submenu" to create a submenu; items added by other plugins and by Obsidian itself are in the list too.
4. "Restore default order and switches" also clears custom icons, separators and submenus.

### Adjusting columns
- Right-click a header or cell in the tag, property or attachment manager → "Column format…": align left / center / right, custom shift distance, wrap, auto-fit (this column / all columns), custom column width, reset this column's format.
- Drag the line between columns to change its width.

## Commands

| Command | Description |
| --- | --- |
| Open Focus File Manager in sidebar | Open in the sidebar |
| Open Focus File Manager in main area | Open in the main area |
| Show file manager only / focus zone only / both / cycle view | Switch layout (no default shortcut, set your own) |
| Show file manager / tag manager / property manager in the left area | Change what the left area shows |
| Open tag manager / property manager in a tab | Open a management panel in a new tab |
| Focus the file manager / Focus the note editor | Move focus to the file manager, or back to the last used note |
| Toggle focus between the note and the file manager | Switch back and forth with one shortcut |
| Run automation check now | Trigger a check of the automation rules by hand |

## Installation

**Manual:** download `main.js`, `manifest.json` and `styles.css` from the latest [release](../../releases), put them in `<vault>/.obsidian/plugins/focus-file-manager/`, then enable the plugin in the settings.

**BRAT:** add this repository's URL in the BRAT plugin.

Open it from the ribbon icon on the side or from the command palette ("Open Focus File Manager in sidebar / main area").

## Disclosures

- **No telemetry, no fees, and no connections of its own.** Only the following features connect to the network, and only when you use them:
  - **WebDAV external paths**: connect to the server you entered.
  - **AI background removal in the image editor**: on first use it downloads the model you chose from GitHub (rembg releases) and loads the ONNX runtime from jsDelivr; afterwards it is cached. Without using this feature there is no connection.
- Files outside the vault are only touched when you act: copying / cutting / pasting across vaults (via the system clipboard and a small file `obsidian-ffm-clipboard.json` in the operating system's temp folder), external paths, move and backup rules of the automation, exporting / importing styles or language files to absolute paths, "Show in folder" and "Open with another app".
- **Batch operations on tags, properties, YAML, batch add content, merge / split, moving files and automation rules change or move your files directly.** Back up your vault first, and check the preview before large changes.
  - Renaming, merging and deleting tags changes `#tags` in the note body and `tags` in the frontmatter (frontmatter tags are rewritten as a list); `#text` inside code blocks is not a tag and is left alone.
  - Batch YAML edits and renaming / deleting / adding values of properties are written through Obsidian's frontmatter interface, so comments and original formatting inside the YAML may be tidied away.
  - Tag notes, locks, folders and "last used", as well as the tags, descriptions and categories of attachments, are stored only in the plugin settings and never written into notes.
  - If you choose "plain text" for an external path password, it is stored as is in the plugin data (`data.json`); "encrypted" or "ask every time" is recommended.
- The automation "Move" rules can move files away from where they are; for important rules, use "semi-automatic" for a while to check them.
- A few Obsidian internals that are not public are used (the Bookmarks core plugin, the hotkey settings page, the core Search plugin, property type settings, the list of file-menu event handlers, tab closing and the tab bar structure) and may change with Obsidian versions.
- To list items that other plugins add to the right-click menu, the plugin calls the file-menu handlers they registered when you right-click, and only reads the items they want to add; the original function of that plugin only runs when the item is clicked.
- "Last modified" (off by default) writes a property into the frontmatter of the note you edit when enabled.
- The mobile version is still experimental: cross-vault features, local external paths and AI background removal are desktop only, and touch screens do not support dragging.

## Issues and suggestions

If you run into a problem or have a suggestion, please [open an issue](https://github.com/yuri55448/Focus-File-Manager/issues) on GitHub. Including your Obsidian version, plugin version, theme and steps to reproduce (or a screenshot) makes it much easier to deal with.
