
[![Version](https://img.shields.io/github/v/release/yuri55448/Focus-File-Manager)](https://github.com/yuri55448/Focus-File-Manager/releases)[![Downloads](https://img.shields.io/github/downloads/yuri55448/Focus-File-Manager/total)](https://github.com/yuri55448/Focus-File-Manager/releases)

# Focus File Manager

**English** | [繁體中文](README_zh-TW.md) | [簡體中文](README_zh-CN.md) | [日本語](README_ja.md) | [Deutsch](README_de.md) | [Русский](README_ru.md)

A file management plugin for Obsidian: keep "the files you need right now" at hand instead of digging through the folder tree.

- **File manager** and **Focus Zone**: the Focus Zone holds shortcuts to files and folders, and you can create several named zones.
- **Five layouts**: File manager, File list manager, Dual file manager, Focus Zone, and File manager & Focus Zone. You can also choose what goes in the left and right panes.
- **Three management panels**: tags, properties and attachments, plus an activity log and a trash.
- **Batch operations**: batch rename, batch create, batch edit YAML, batch add content, merge/split files, move files by tag or YAML, find duplicate/similar files.
- **Automation**: move, copy or back up files by rules (automatically or after asking), and manage external paths outside the vault (local, network drive, NAS, WebDAV).
- **Export**: HTML web pages, Markdown and EPUB.
- **Image editor**: crop, adjust, filters, annotate, stitch, background removal, GIF and more.
- **Tab bar, keyboard control, Vim-style keys and context menu management**.

<div style="
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 8px;
  height: 1000px;
">

  <!-- Main image (left) -->
  <div style="height: 100%; overflow: hidden;">
    <img src="attachments/Pasted%20image%2020261211115712.png"
         style="width:100%; height:100%; object-fit:cover; border-radius:8px;">
  </div>

  <!-- Small images (right) -->
  <div style="
    display:grid;
    grid-template-rows:repeat(3, 1fr);
    gap:8px;
    min-height:0;
  ">
    <img src="attachments/SnowAir_2026-12-11_12-03-02.png" style="width:100%;height:100%;object-fit:cover;border-radius:8px;">
    <img src="attachments/SnowAir_2026-12-11_12-03-05.png" style="width:100%;height:100%;object-fit:cover;border-radius:8px;">
    <img src="attachments/SnowAir_2026-12-11_12-03-11.png" style="width:100%;height:100%;object-fit:cover;border-radius:8px;">
  </div>

</div>

## Overall structure

```mermaid
flowchart LR
    subgraph Toolbar
        T1["Layout buttons<br/>(cycle or separate)"]
        T2["Tag management"]
        T3["Property management"]
        T4["Attachment management"]
        T5["Activity log / Trash"]
        T6["Plugin settings"]
    end
    subgraph Left["Left pane (default)"]
        L1["File manager"]
        L2["File list manager"]
        L3["Tag / Property / Attachment management"]
    end
    subgraph Right["Right pane (default)"]
        R1["Focus Zone"]
        R2["Second file manager"]
    end
    T1 --> L1
    T1 --> L2
    T1 --> R1
    T2 --> L3
    T3 --> L3
    T4 --> L3
    T5 --> LOG["Activity log window<br/>Log / Messages / Trash"]
    L1 -- drag to add --> R1
    L1 -- right-click batch actions --> BATCH["Batch rename / YAML / move / export…"]
    AUTO["Automation rules"] --> LOG
```

## Release notes

### 3.1.0

This version greatly expands automation and the image editor, turns **local external folders into "mounts" inside the vault**, lets every info element be styled on its own, adds modification time, adds scroll buttons, a tab manager toggle and four tab display modes to the tab bar, and makes expanding and collapsing large numbers of files much faster. It ends with a project-wide review that removed duplicate, dead and inconsistent content and fixed translations and wording. The changes are grouped by topic below; see "Features" and "How to use" for details.

**Automation**
- The rule list now uses **summary cards** showing only the condition, source, destination, run mode and **run history** (last run, run count, files processed). Each card can be toggled, edited, moved up or down, duplicated or deleted; manual rules have a "Run" button. This applies to both the "Move" and "Backup" tabs.
- New **edit window** with five sections: Basics, Conditions, Source, Destination and Run mode. It edits a draft that is written only when you press "Save" and discarded with "Cancel"; it can be **dragged and resized**, and remembers its size.
- Destinations:
  - New rules start with "Destination 1 (move)" and "Destination 2 (copy)"; a destination without a path is not run.
  - A rule can have **only one "move"**; setting another to move turns the other destinations into copies to avoid conflicts.
  - "Modify YAML value" can be **added more than once**.
- Two attachment options: "Move attachments when moving/copying notes" (off by default) and "Update attachment paths when moving/copying notes" (on by default; greyed out while the former is on). When copying a note, relative attachment links are rewritten so they stay valid at the new location.
- "Check once now" is renamed to "**Run all once now**", and "Back up now" to "**Back up all once now**".
- The **first check** after startup now waits until Obsidian has built its index and the interface is idle, then scans the vault in chunks, so startup is no longer slowed down.

**External paths: local folders are now "mounted"**
- Local folders, drives and network shares (IP/UNC/NAS) no longer appear as a separate virtual tree. A **link** is created inside the vault (junction on Windows, symbolic link elsewhere), by default at `External/<display name>`; the location can be changed in the edit window.
- Once mounted it is an **ordinary vault folder**: move, edit, rename, search, batch rename, tags and properties, automatic link updates, Focus Zone, sorting and marks all work directly, with no separate feature set for external paths. Local entries therefore no longer offer the old external-only move/copy/edit/import functions.
- Mounts are verified at startup, **checking only the link inside the vault without touching the external folder**, so an offline drive or NAS will not freeze the interface. Only "Recheck mounts" on the settings page actually tests that the external folder is reachable (asynchronously, with a timeout).
- The toggle on an external path card creates the link when on and removes it when off (only the link is removed; external files are unaffected). The edit window has a "Mount / Unmount" button and a status description.
- Mounted folders show a small link icon after their name and offer "Unmount external folder" in the context menu. **Safeguard**: a mounted folder (and any parent containing it) cannot be deleted as a whole inside the vault, because Obsidian would follow the link and delete the real external files. Renaming or moving a mounted folder updates the settings automatically.
- Existing automation and backup rules that referenced a local external path **need no changes**; they point to the mounted vault path automatically.
- Local entries no longer have "modify / write / delete" permission switches (after mounting, Obsidian's built-in operations handle the files and the plugin cannot intercept them).
- **WebDAV / URL paths are unchanged**: they remain a separate external path section with browsing, editing, creating, renaming, deleting, move/copy, import into the vault and all permissions, and also work on mobile.

**Progress window and batch queue**
- Exporting HTML, Markdown or EPUB and batch saving images now use a shared **progress window**: progress bar, current item, elapsed and estimated remaining time, with **pause, resume and cancel**. Output files are listed as they appear; click one to jump to and highlight it. The window stays open by default, or can close when done. Files already written are kept if you cancel.
- Batch delete, batch rename, batch YAML edit, property batch edit, batch create, duplicate cleanup and move/copy on WebDAV paths now run as **queued, chunked tasks**: items are processed one by one while yielding to the interface, and the progress window appears automatically from 25 items.

**Large vaults and performance**
- **Expanding or collapsing redraws only the clicked folder** instead of the whole tree, so speed no longer drops as the total number of files grows (a folder with 1,368 files used to stall 1–2 seconds on every expand).
- Folders with many items are **rendered in batches**: 150 first, then 200 at a time, loading the next batch as you near the bottom. Locating an item that is not loaded yet loads its batch first, and "Select all" loads every batch first.
- **Sort results are cached**: if folder contents, sort settings, pins and manual order are unchanged, the previous order is reused. The tokenizer and comparer for name sorting are also built only once (in the test environment, sorting about 1,400 "Chapter N" file names went from about 100 ms to 2 ms).
- Content changes in the editor or preview (typing, switching view) no longer recalculate the tab bar.
- Attachment management: the next batch loads automatically, video thumbnails load only when visible, and off-screen rows and cards skip layout.
- Whole-vault scans for automation and backup now run in chunks.

**Displayed information**
- **Each element can be styled separately**: extension, creation time, modification time, size, statistics and YAML info can each use "Follow default", "Plain text" or "Box". The former "Info style" is now the default for these items.
- New "**Files: show modification time**" (off by default), also usable in custom ordering.
- Creation time and size used to share one set of appearance settings and are now **independent** (color, position, behavior when space runs out). Old settings are split automatically; nothing needs to be reset.
- Folder statistics now read "19 files · 1 folder".

**Tab bar**
- New "**Show left/right scroll buttons**" and "**Enable tab manager**" toggles (both on by default); left and right side tab bars get up/down scroll buttons.
- New "**Tab display**" setting (top/bottom tab bars):
  - **Responsive** (default): Obsidian's original style.
  - **Full**: every tab shows its full title; use the mouse wheel or scroll buttons when they do not fit. Switching tabs scrolls the tab into view.
  - **Overflow**: fill the tab bar as far as possible and collect the rest in a "More" menu (the button shows the count); the active tab always stays on the bar. "Maximum tabs shown" can be set.
  - **Dynamic truncation**: inactive tabs have a fixed width and are truncated with …, the active tab shows its full title, which follows as you click other tabs. The width is adjustable.

**HTML export**
- **Interface language** moved from the navigation bar into the settings (gear) menu; the content language dropdown now has a "Content language" label on its left.
- The settings menu is regrouped into Interface, Reading, Sidebar and Theme transition, with a new **font size** option (70%–200%, slider or −/+, resettable and remembered). Reset buttons are now icons.

**Activity log**
- Three new record types: "**Copy**" (automation copies, including external paths), "**Export**" and "**Error**" (failed automation or backup, with the reason). Moves and copies on WebDAV paths are logged too.
- New "**Log action colors**" appearance setting: each action's color can be customized and restored.

**Image editor**
- New tools:
  - **Perspective correction**: drag the four corners, with a small live preview in the panel.
  - **Upscale / super-resolution**: high-quality upscaling with sharpening, or AI; merged with "Resize" into one tool, "Resize & upscale", with tabs.
  - **Watermark removal**: select with a brush or rectangle; built-in fill from surrounding pixels, or AI. Merged with "Add watermark" into one tool, "Watermark", with tabs.
  - **Filters**: 14 presets with adjustable strength, vignette and grain.
  - **Black and white**: grayscale (with channel mixing), pure black and white (optional dithering), duotone, invert.
  - **Blur**: Gaussian, motion and zoom, optionally keeping the center or a horizontal band sharp (tilt-shift).
  - **Pixelate**: with Game Boy, CGA, PICO-8 and other palettes and dithering.
  - **Borders and rounded corners**: solid, double, dashed, shadow; corners can be rounded up to a circle.
  - **Transparency**: make a color transparent, transparency by brightness, overall opacity, fill transparent areas with a color.
  - **Stickers**: built-in emoji or your own images, which can be dragged, rotated, flipped and made translucent.
  - **Image info and EXIF**: dimensions, format, file size, dominant colors, and EXIF data such as camera, aperture, ISO and GPS, copyable in one click. Saving from the editor re-encodes the image, so EXIF is not kept in the new file.
- **Merged tools**: "Adjust + color channels + filters", "Draw + mosaic + stickers", "Resize + upscale/super-resolution" (named "Resize & upscale") and "Add + remove watermark" (named "Watermark") are each one tool with tabs.
- **Bring your own AI**: AI background removal, super-resolution and watermark removal now use your own HTTP API or local ONNX model, configured in the "AI settings" window; by default nothing connects or downloads. The window lists links to open-source projects whose LICENSE has been confirmed as MIT (rembg, BiRefNet, Real-CUGAN, waifu2x, nunif, MI-GAN, ONNX Runtime). The buttons only open the project page; you choose and download models yourself (check each model's own license separately). The former built-in background removal model download is gone. API keys are stored in plain text in the plugin data file.

**Languages**
- Japanese completed: every new string has a Japanese translation, and Japanese, Traditional Chinese and Simplified Chinese have the same number of strings.
- Simplified Chinese now uses mainland terms consistently (for example 文件夹、文件、设置、菜单、默认、质量、缓存、记录、保存、链接、窗口), and leftover Traditional characters were fixed (for example 「專注区」「右鍵選单」「貼上」).
- Traditional Chinese now uses the agreed terms 「文件夾、文件、文件名、擴展名、庫、搜索、插件、窗口、音頻」; "Convert" is always 「轉化」, and the strings "Colors / Line / Filter", which mean different things on different screens, are translated separately.
- The command "Toggle view (file manager → Focus Zone → both)" is renamed to "**Cycle layouts**" (there are now five layouts, and their order is customizable).

**Project-wide review**
- Translations: removed 239 duplicate definitions overridden by later ones and 22 translations for removed features; revised 97 Traditional and 202 Simplified Chinese strings (terms and characters); added 6 (strings split by context and strings for merged tools).
- Terms: Traditional Chinese consistently uses 「**文件名、擴展名**」 instead of mixing in 「檔」 forms; 「保險庫」 became 「庫」; 「浮水印」 in Simplified Chinese became the mainland 「水印」.
- Code: removed 6 unused functions and variables; 13 sort comparers now use a shared one (`localeCompare` with options rebuilds the comparer every time); 2 row-by-row DOM scans became direct lookups; the quick search box's global listener is removed when the view closes; Mac shortcut detection uses Obsidian's `Platform`; rows are no longer cleared with `innerHTML`.
- **Friendlier to Obsidian review**: HTML export no longer assigns to `innerHTML` (uses `DOMParser`); read-then-modify operations use `Vault.process` (tag editing, the table of contents of split notes); the deprecated `workspace.activeLeaf` and global `window.app` are no longer used; activity log colors use CSS variables instead of creating `<style>` elements.
- Styles: removed 2 empty rules, plus `scrollbar-width` and `!important` (Obsidian review warns about them).
- Documentation: updated outdated content such as AI background removal, the notices, backup button names and wording.

**Interface and polish**
- The automation editor, external path editor, AI settings and location picker have fixed default sizes, so they no longer jump when you switch options, and can be dragged and resized; the batch rename and YAML editor windows likewise have a fixed height.

**Fixes**
- Fixed the perspective correction **preview that could not be exited** in the image editor (it is now a small preview in the panel and leaves the main view alone).
- Fixed the "Reset" button text in the exported HTML settings menu wrapping onto two lines.
- Fixed the exclusion rule input in the automation editor being too small.
- Fixed the help text of the video editor's "Export" tab using a different Chinese word from the tab name.

### 3.0.0

This version adds a large number of features since 2.1.0 and fixes and tidies up many old problems. The changes are grouped by topic below; see "Features" and "How to use" for details.

**Layouts and interface**
- **Five layouts**: File manager, File list manager, Dual file manager, Focus Zone, and File manager & Focus Zone. Switch with one **cycle button** on the toolbar (choose which layouts to cycle and in what order), or split them into separate buttons.
- New "File manager area style" setting: **Cycle** (default) or **Custom panes**, which fixes a left and right pane, each with a dropdown: file manager, folder tree, file list, second file manager, Focus Zone, tags, properties, attachments.
- **File list manager**: the left side shows only the folder tree and pinned/bookmarked folders; the right side shows the files in the clicked folder.
- **Dual file manager**: two file managers side by side; dragging between them moves, holding Shift copies.
- The divider between the panes can be set to **expand on hover**: one pane collapses to a thin strip and expands when the mouse is over it; the width is remembered.
- New **search box** above the file manager, supporting `tag:` `file:` `path:` `ext:` `content:`, plus `/path` and `//locate anywhere in the vault`.
- Folder expand **animations** (vertical slide, waterfall, fade, zoom, slide from left, flip), with adjustable duration, easing and per-row delay.
- Indent guides gain a "**Follow theme**" mode (default): indentation and lines are drawn entirely by the theme or Obsidian; there is also a "tree lines" template (`│ ├── └──`).
- Tree row indentation, selection box area and expand icon position now use the same structure as Obsidian's native file explorer, so themes (such as steampunk gear icons) apply directly.

**Display and marks**
- "**Element appearance and position**": file names, folder names, file info, statistics and YAML info can each set position (after the name, below the name, far right of the row), color, and behavior when space runs out (truncate, wrap, shrink to …). Info style can be **plain text** or **box**.
- "Custom sort position" lets you drag or right-click to adjust the line and order of each element.
- **Show YAML properties next to notes**: choose property names and display labels, and restrict or exclude paths.
- **Focus path**: only the paths of the current note and its linked notes stay normal, the rest are dimmed; the current note can be followed automatically.
- **Icons by file type** (image, video, audio, PDF, code, archive, Office…), or for a single extension.
- The open icon can "float over the file" or "follow the file info order".
- **Highlight background and highlight box**: background highlight for newly added items (after right-click create, batch create and export), highlight box for selection windows, highlight box and background for selected items, each with its own toggle and color; an empty color follows the theme.
- Every color setting has a **color picker**: HEX/RGB input, common colors, custom colors, screen eyedropper.

**Attachment management (new)**
- "Attachment management" on the toolbar lists all non-Markdown files in the vault, by **path** or **custom categories**, with four views (details, thumbnail + details, image grid, single image row), type filters, search and column selection.
- Each attachment can have **tags**, a **description** and **categories**, stored only in plugin data; files are not modified.
- When moving attachments you can choose whether to **update links in notes**; on name conflicts you can be asked, add a number, overwrite or keep both.

**Activity log and trash (new)**
- Activity log: records creating, modifying, moving, renaming, deleting and backing up files; plain text files can be **compared for changes**; search, sort and export.
- "Messages" tab: collects actions from semi-automatic rules awaiting your confirmation.
- **Trash** (`.trash`): preview, restore, delete permanently, empty, search (`before:` `after:` `larger:` `smaller:`), or open in the system file manager.

**Automation and external paths (new)**
- **Automation**: "Move" rules (move, copy or both, with multiple destinations) and "Backup" rules; semi-automatic (ask first) or fully automatic, with weekday and time limits.
- **External paths**: show folders outside the vault in the file manager: local, drives, network shares (IP/UNC), NAS, WebDAV. Each path has read/modify/write/delete permissions; passwords can be plain text, encrypted or entered each time.

**Export**
- **Export HTML**: separate or merged export; seven theme styles (Simple, Basic, GitHub-like, Steampunk, three of which each come in "sidebar + content" and "sidebar + content switching"); navigation bar, full-text search, content language switching, light/dark/auto theme with transition, image lightbox, embeddable attachments.
- **Export MD/EPUB**: export Markdown or EPUB (optional cover image, which can be moved and scaled to fit the recommended size).

**Batch and file tools**
- **Merge/split files**: merging supports ordering, previewing and editing the result; splitting works by heading level or a custom separator line, and each part can be previewed and edited.
- **Batch add content**: add content to many files at the start, end, under a heading, at a given line and more, with variables and Templater.
- **Custom copy**: customizable formats for copying paths and names (absolute, relative, tree, indented tree).
- **Custom structure**: paste a tree, indented or path list to create a whole set of folders and files at once.
- **Find duplicate/similar files**: identical content, same or similar names, similar text, similar images, similar video/audio; set an original path, preview and compare, delete or move.
- "**Open with another app…**", **drag files or folders in from the system**, **drag into a note to insert a link** (format configurable per file type).
- "**Move to a specific location…**": pick the location from a preview, with search and arrow keys.

**Image editor (new)**
- Edit one or more images: crop, rotate and flip, adjust, filters, text and shape annotations, number markers, mosaic and pixelate, watermark, background removal (including AI), stitch and split, compose and stack, make GIFs; save as a new file or overwrite.

**Tab bar (new)**
- The tab bar can be at the top, bottom, left or right; side bars can show icons only. Supports frame colors for split note areas, the new tab page, new tab position, close tab behavior, and **show on hover** for the tab bar and title bar.
- "**Tab manager**" window: search, multi-select, pin, bookmark, split, move to a new window, close other tabs.

**Keyboard control and context menu management**
- Keyboard control: focus the file manager, move between sections (Tab/Shift+Tab), switch panels, close the topmost window, plus a yazi-like key mode.
- Context menu management: file manager, tag management, property management and attachment management **each have their own** menu settings; items are numbered; settings can be exported/imported; "Move to a specific location" lists are shown as previews.

**Improvements and cleanup**
- The settings page is split into ten categories: General, Display and marks, Tab bar, Appearance, Context menu management, Keyboard control, Batch and templates, Export HTML, Automation, External paths.
- Settings that depend on another toggle are indented with a colored line, and are greyed out and not editable while the toggle is off.
- Removed leftover code of the discontinued "tab stacking" and old translations, unified Traditional Chinese terms (文件夾, 搜索, 窗口, 插件), and added missing Traditional Chinese, Simplified Chinese and Japanese translations.
- The dividers in "Move to a specific location" match the settings page: both are drawn as a single line.
- The image editor now asks for confirmation before deleting a custom collage template.

**Fixes**
- Fixed **misaligned indent guides** in the file manager (now aligned with Obsidian's native file explorer).
- Fixed **incorrect display** when switching between file manager, tag management and property management, and the layout changing to "File manager & Focus Zone" after switching from the Focus Zone.
- Fixed other layouts staying blank after cycling layouts until a restart.

### 2.1.0

This version rebuilds batch rename, adds Vim-style keys, context submenus and movable windows, and splits the settings page into categories instead of rendering everything at once.

**Batch rename and batch create**
- "Schemes" are renamed to **templates**, and no template is used by default; old schemes are converted automatically.
- New **edit formats**: name format/numbering, remove name format/numbering, change case, characters/strings (replace, delete, move), list replacement. Stack several steps: "Convert" adds a pending step, and files are renamed only when you press "Apply".
- The preview below **updates live** as you change parameters (settings not yet converted are shown too, with a hint).
- Numbering supports start value, step (can count down), zero padding, numbers to skip, cyclic skipping (`1 3 5 7`), letter sequences (`a b c`, `Z Y X`), grouped styles (`A1 A2 A3 B1 B2 B3`), Chinese numerals (`一二三`, `壹貳參`), time and folder.
- The name format can go at the start or end of the name, or before/after/between the Nth characters, also counting from the end.
- Remove format can strip leading/trailing numbers, dates, times, bracketed text and extra spaces; custom regex and characters/strings have **common patterns** you can click to fill in.
- Each file has a **checkbox**, with select all, select none, invert, and ticking files whose names contain the strings you enter and confirm.
- **Batch create** now names first, then creates.

**Paste, create and move**
- In manual sort, after selecting a file you can paste **above or below** it.
- New context menu "**Create here**: note / folder / Base / canvas / template daily note" and "Batch create here…".
- Context menu "**Quick move up/down…**": move the selected items above or below an item in bulk.
- Pinned items can also swap places with each other.

**Context menu**
- **Submenus**: custom name and icon, nestable, individually enabled or disabled.
- "Context menu management" lists both **built-in Obsidian** items and those **added by other plugins**.
- "Right-click create other file types" is removed: items added by other plugins now appear automatically.
- "Copy full path" is renamed to "**Copy device path**".

**Vim-style keys and hotkeys**
- File manager, tag management and property management can be operated with Vim-style keys, following Obsidian's Vim setting, and can read `.obsidian.vimrc`.
- New commands: focus the file manager / focus the note editor / toggle focus between them.
- Setting "Key to open the context menu" (default `Alt+M`).

**Other**
- Large windows are now **movable floating windows**.
- Name sorting supports **Chinese numerals**.
- New toolbar **＋** (open in a new tab), "When closing a tab" setting, and "Last modified time".
- The settings page is split into categories and builds only the current one.

**Fixes**
- Fixed nothing happening when clicking above or below after "Paste" or "Create here" asked.
- Fixed numbering settings still showing after `{n}` was removed from the batch rename format.

### 2.0.0

This version adds tag and property organization tools, batch operations and more sorting and menu settings.

- **Tag management** and **property management**: organize tags and properties across the vault (sort, nest, search, rename, merge, delete, folder categories, remove duplicate tags, batch change types…).
- **Batch edit YAML**, **batch create**, **list replacement** in batch rename, **move files by tag**, **move files by YAML**, **copy names**.
- **Context menu management**, **Sort this folder…**, **folder position**, **hide/exclude files**, and "Locate in Focus File Manager" in the tab context menu.
- Fix: open symbols were still forced to show after turning off "Show open symbol".
- Removed the toolbar "Refresh" button (open marks update automatically).

### 1.0.0

First release: file manager and Focus Zone, batch rename, manual sort, open marks and bookmark sync, theme compatibility, indent guides, multiple languages.

## Features

### Layouts and views
- **Five layouts**

| Layout | Content |
| --- | --- |
| File manager | Only the file manager |
| File list manager | Folder tree + pinned/bookmarked folders on the left; files in the clicked folder on the right (files only, no subfolders) |
| Dual file manager | Two file managers side by side; dragging between them moves, holding Shift copies |
| Focus Zone | Only the Focus Zone |
| File manager & Focus Zone | Both side by side |

- **File manager area style** (setting): "Cycle" lets the toolbar button switch between these layouts; "Custom panes" fixes a left and right pane, each with a dropdown offering file manager, folder tree, file list, second file manager, Focus Zone, tags, properties and attachments.
- **Click to switch panels**: choose and order which layouts the cycle button goes through (used only when the top button is "Cycle button (merged)").
- **Hover-to-expand divider** (with two panes): collapse one pane to a thin strip that expands over the other on hover; drag the edge of the expanded pane to set its width, which is remembered. The normal divider can also be dragged (double-click to reset).
- Open in the left sidebar or the main area; optionally open in the left sidebar when the plugin is enabled. Top buttons can show text, icons or both.
- Two file manager styles: **Tree** (expandable folders) and **Computer** (path bar, back/forward/up, clickable path segments, right-click to copy the path, mouse back/forward buttons, Alt+←/→, Backspace).
- A **search box** can be shown above the file manager, file list, dual file manager and Focus Zone (see "Search").
- The **＋** at the right of the first toolbar row opens the file manager in a new tab (hidden when already in the main area).
- The settings page has ten categories, and its search box searches all of them; type `#` to list every section and jump to it. Settings that depend on another toggle are indented with a colored line and greyed out while it is off.

### Search
The search box above the file manager supports the following syntax (all terms must match; prefix a term with `-` to exclude it):

| Syntax | Meaning |
| --- | --- |
| `keyword` | Fuzzy match on file/folder names |
| `"exact phrase"` | Quoted text is matched as one phrase |
| `file:` `path:` | Name contains / full path contains |
| `ext:png,jpg` | Extensions (comma separated) |
| `tag:project` | Notes with this tag (including nested tags) |
| `content:` | Search inside text files (may be slow in large vaults) |
| `/Projects/2026/` | Path mode: browse by path, list that folder, Tab completes |
| `//proj notes` | Locate anywhere: fuzzy search by path, Enter shows it in the list |
| `-tag:draft` | Exclude |

Tab moves to the results (then use `j` `k`), Shift/Ctrl+Enter opens in a new tab, Esc closes the results (press again to leave the box).

### Focus Zone
- Create several named zones (tabs) and rename, delete or reorder them.
- Add via "Add to Focus Zone…" in the context menu or by dragging from the file manager; remove via the context menu or by dragging back.
- Folders can "include all levels" or "include the current level only".
- **Temporary folders**: virtual folders that exist only in the Focus Zone to organize shortcuts; no real folder is created.

### Select, copy and move
- Ctrl/Shift multi-select, select all, copy/cut/paste (hotkeys or context menu), also **across vaults** on desktop; copy the relative path, device path or **name** (in bulk, one per line).
- **Custom copy…**: choose absolute path, relative path, tree or indented tree, with optional indent width and "/" after folders.
- Selection mode: on desktop, right-click "Enter selection mode"; on mobile, **swipe right**, then tap more items, or swipe right on a lower item to select everything in between.
- Drag to move. The **cross-level move** toggle can restrict dragging to the same level; when off, other levels are dimmed while dragging.
- Double-click (or F2) to rename.
- **Paste position**: in manual sort, paste above or below the selected file (setting "When pasting": below / above / ask).
- **Quick move up/down…**, **Move to a specific location…**: pick a position from a preview list, with search and arrow keys, plus "Move to top / up one / down one / to bottom".
- **Drag files or folders in from the system** (setting, off by default): drag items from the system file explorer onto the file manager and choose to move or copy them into the vault.
- **Drag into a note to insert a link**: drag from the file manager or attachment management into the editor; notes and files insert `[name](path)`, images insert `![name](path)`. The link format for each type (image, video, audio, note, PDF, other) can be customized or follow Obsidian's link settings.

### Batch operations
- **Batch rename**: stack several steps with a live preview; "Convert" adds a step, and only "Apply" actually renames.
  - Five edit formats: name format/numbering, remove name format/numbering, change case, characters/strings (replace, delete, move), list replacement.
  - Name format tokens: `{n}` number, `{a}`/`{A}` letter, `{name}` current name, `{i}` order, `{time}` time, `{folder}` folder name, `{ext}` extension; for groups use `{n1}` `{n2}` `{a1}` `{A1}` `{a2}` `{A2}`.
  - Numbering: start value (digit, letter or Chinese numeral), step, zero padding, skipped numbers, cyclic skipping, group size, number style (auto / Arabic / 一二三 / 壹貳參). Time can be now, creation time or modification time.
  - Each file has a checkbox; steps can be saved as a **template**; a folder's context menu can also batch rename the files inside it.
- **Batch create**: choose the type (note, folder, template daily note, Base, canvas…), count and names, name them in the preview, then press "Create". The limit per run is 10 by default and can be raised to 50.
- **Custom structure…**: paste a tree (`├── └── │`), an indented list (spaces/Tab), or relative or absolute paths. It is checked as you type and shows how many folders and files will be created. A trailing `/` means a folder, files without an extension default to `.md`, and only text types are allowed. For existing names, overwrite all (old files go to the trash), skip all or decide one by one.
- **Batch edit YAML**: add, edit, delete and sort properties on all or some files; date and date-time types, a different value per file, preview (with source comparison) and saved schemes.
- **Batch add content…**: add content to the ticked files at the very start, the start of the body (after YAML), the end, under a heading, after a line number, or after lines containing some text. Supports variables (`{{name}}` `{{filename}}` `{{path}}` `{{folder}}` `{{ext}}` `{{index}}` `{{count}}` `{{date}}` `{{time}}` `{{datetime}}` `{{date:YYYY/MM/DD}}`) and **Templater** syntax; each file can have its own content, files that already contain the text are skipped, and you preview before anything changes.
- **Merge/split files…**
  - Merge: reorder (drag ⋮⋮ or ↑↓), separator between files (horizontal rule, blank line, file name as heading…), YAML handling (keep first only / keep all / remove all), edit after preview; originals can be kept or trashed.
  - Split: by heading level or by a separator line that matches (equals / contains / regex); choose whether to keep the heading line, what to do with the preamble, and the file naming rule; preview and edit each part. Originals can be kept, replaced with links to the new files, or trashed.
- **Move files by tag / YAML**: see below.
- **Find duplicate/similar files…**: see below.

### Find duplicate/similar files
- Scope: the whole vault, the right-clicked folder, or several paths you add; optionally only certain extensions.
- Methods (can be combined): identical content (size and hash), same or similar names (including "(1)", "copy", "副本"), similar text, similar images, similar video/audio (same duration, close size).
- Results are grouped and sortable by space used or file count; each group offers "Keep this, mark the rest". With two or more paths you can set one as the **original path**, and everything else counts as a duplicate.
- Compare side by side, then delete (to trash) or move the marked files; at least one file per group is always kept.

### Tag management
- Lists all tags with number, status, name, note, last used and count; column widths are draggable.
- First-row buttons: sort (name A→Z / Z→A, last used new→old / old→new, manual), show nested tags, expand/collapse all, search, remove duplicate tags, **＋** to open in a tab.
- **Status (lock)**: locked tags cannot be renamed, deleted or merged.
- **Tag notes**; **last used** is shown as `m`/`h`/`d`/`y`.
- Context menu: create tag, search (include/exclude, conditions accumulate), copy name (optionally with #), rename, selection mode, merge, delete, lock, folder categories, expand files using this tag, move up/down/out a level/in a level.
- **Remove duplicate tags**: finds similar tags by name similarity; choose which to keep, then merge or delete. The threshold is adjustable.
- The **⌄** left of a tag name expands the notes using it.

### Property management
- Lists all properties with number, type icon, name and count; the icon follows the type Obsidian assigns.
- First-row buttons: sort (name A→Z / Z→A, manual), expand/collapse all, search, **＋** to open in a tab.
- List types can be expanded to show each value and its use count; right-click a value to rename or delete it (applies to all notes).
- Context menu: property type (batch), rename (batch), delete (batch), selection mode, copy (name / type + name / with values), add value (batch), search, create property, folder categories, move up/down/out/in a level.
- Folders created here also serve as categories when picking vault properties in "Batch edit YAML".

### Attachment management
"Attachment management" on the toolbar lists **all non-Markdown files** in the vault.

- **Display**: by path (tree) or custom categories; views: details, thumbnail + details, image grid, single image row.
- **Filter**: attachment types (image, video, audio, PDF…, images by default). Each type's extensions can be edited in settings, and you can add your own types.
- **Search**: name, extension (`.png`), tag (`#tag`), description.
- **Columns**: choose and reorder columns; "Column format…" is also in the column context menu.
- **Tags, descriptions and categories**: stored only in plugin data; files are not modified. Categories have custom names, background and text colors.
- Context menu: open in a new tab, open with the system app, reveal in the file manager, copy link (relative or absolute), add to/remove from category, edit description and category, batch rename, edit image, delete (to trash).
- **Include external paths** (setting): also list attachments in external paths (local folders only); off by default.
- **Moving attachments** (setting): links in notes are "updated automatically (default) / asked each time / not updated"; on name conflicts you can be asked, add a number, overwrite or keep both. With "Move attachments when moving notes", an attachment also used by other notes is copied instead.
- Preview: images, video, audio and more preview directly; for large or unsupported files you are prompted to use the system app.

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
Open with the button on the file manager toolbar, left of "Plugin settings". The window has three tabs:

| Tab | Content |
| --- | --- |
| Log | File creation, modification, moves, renames, deletion and backups. Search (name, path, extension, date, time), sort (new→old / old→new), export, clear; "Modify" entries of plain text files offer **Compare** to see the differences. Logging can be toggled and the maximum number of entries set (500–50000) |
| Messages | Actions from semi-automatic rules awaiting confirmation; confirm or ignore individually or all at once; unanswered ones move here after a timeout |
| Trash | Browse `.trash`: preview, restore (to a chosen folder), delete permanently, empty; search syntax `file:` `path:` `ext:` `before:` `after:` `larger:` `smaller:` and `-exclude`; can be opened in the system file manager |

> The trash has content only when Obsidian's "Deleted files" setting is the `.trash` folder.

### Automation
Settings → "Automation". There are two rule types: **Move** and **Backup**.

```mermaid
flowchart TD
    A["Scheduled check<br/>(interval, hours, weekdays configurable)"] --> B{"Matches a rule?"}
    B -- No --> A
    B -- Yes --> C{"Mode"}
    C -- Automatic --> E["Run the action"]
    C -- Semi-automatic --> D["Show prompt / add to Messages"]
    D -- You confirm --> E
    D -- Ignored or timed out --> F["Skip or move to Messages"]
    E --> G["Write to activity log"]
    F --> G
```

- **Move rules**: each can "move", "copy" or both, with **multiple destinations** (only the first "move" actually moves; the others are treated as copies).
  - Type **Notes (YAML properties)**: move or copy notes matching YAML conditions. Conditions support "contains", "=", `> < ≥ ≤` (numbers, dates `2026-12-05`, times `09:30`, relative dates such as `today`, `now+3d`, `today-1w`) and ranges (left ≤ property ≤ right); combine with AND/OR. Each note gets only the first matching rule.
  - Type **Files (external paths allowed)**: move or copy files in the vault or external paths by name, extension (`jpg, png, *.pdf, report*`) or path.
  - Destinations can "put into a new folder" and use name rules (`{name}` `{ext}` `{date}` `{time}` `{datetime}` `{date:YYYYMMDD}` `{seq}` `{prop:property}` `{folder}`); on name conflicts you can be asked, add a number, overwrite, skip or keep both.
- **Backup rules**: copy files "modified since the rule was created (or since the last backup)" to the backup path; an existing backup can be overwritten or both kept (timestamped).
- Each rule has its own settings: enabled, mode (semi-automatic/automatic), search and excluded paths, check interval (months, days, hours, minutes, seconds or milliseconds, minimum 200 ms; **very short intervals search the whole vault repeatedly and may cause stutter**), active time window (weekdays, hours, days of the month), and only check the note being edited.
- The command "Run automation check now" triggers it manually.

### External paths
Settings → "External paths": bring locations outside the vault into the file manager. There are two approaches depending on the path type:

```mermaid
flowchart LR
    A["Local folder / drive<br/>network share (UNC) / NAS"] -- Mount (create link) --> B["In vault: External/name"]
    B --> C["Exactly like a normal vault folder<br/>move, edit, search, tags, link updates…"]
    D["WebDAV / URL"] --> E["Separate External paths section"]
    E --> F["Browse, edit, create, move, copy<br/>import into vault (works on mobile)"]
```

**Local, drives and network shares (mounted)**
- A link is created in the vault (junction on Windows, symbolic link elsewhere), by default `External/<display name>`, changeable via "Mount location in vault" in the edit window; duplicate names get a number. Once mounted it is a normal vault folder: every file manager feature applies, with no separate "external" behavior.
- The toggle on the external path card mounts (creates the link) or unmounts (removes only the link; external files are unaffected). The edit window has a "Mount / Unmount" button and a status: mounted, not mounted, linked but external folder unreachable (disk or network offline), name already linked elsewhere, or a real folder with that name already exists in the vault.
- Mounts are verified at startup by looking only at the link, so an offline external disk will not freeze Obsidian. "Recheck mounts" next to the settings page title actually tests reachability (asynchronously, with a timeout).
- Mounted folders show a small link icon; "Unmount external folder" removes the link and disables the path. **A mounted folder and its parent folders cannot be deleted as a whole inside the vault** (you are told to unmount instead), otherwise Obsidian would follow the link and delete the real external files. Renaming or moving a mounted folder updates the settings automatically.
- Automation and backup rules using this path point to the mounted vault path automatically.
- Obsidian's built-in operations handle mounted files, so local entries have no "modify / write / delete" switches; the system permission icons are still shown.
- Desktop only. Windows junctions can only point to local disks; network shares (UNC) fall back to a symbolic link, which may require Developer Mode or administrator rights. Obsidian indexes the whole external folder, so for large ones mount a subfolder rather than an entire disk. Obsidian Sync, Git and other sync or backup tools may treat links differently, and changes made by external programs may appear with a slight delay.

**WebDAV / URL paths (separate section)**
- Shown in the "External paths" section of the file manager: browse, create notes/files/folders, rename, delete, move and copy (into the vault or another external path), edit external md and text files (Ctrl+S saves); vault files also have "Move/copy to external path…", and you can **import into the vault**. Works on mobile.
- Each path can have an account and a **password storage method**: plain text in plugin data, **encrypted** (the key stays on this device, not in the vault and not synced), or **enter each time** (kept in memory only, asked again after restart).
- **Permissions**: read, modify, write and delete icons: lit = allowed by system/server, dim = not allowed, dashed = unknown. You can also disable modify/write/delete (read only) in the plugin. Move and backup rules respect these permissions.
- "Test connection" confirms the path works.

### Export
Right-click selected notes or folders and choose "Export HTML…" or "Export MD/EPUB…".

```mermaid
flowchart LR
    S["Select notes / folders"] --> M{"Export mode"}
    M -- Separate --> A["One file per note<br/>folder structure can be kept"]
    M -- Merged --> B["Everything in one file<br/>folders become headings"]
    A --> F{"Format"}
    B --> F
    F -- HTML --> H["Theme style + navigation + attachments"]
    F -- MD --> MD["Markdown + attachment folder"]
    F -- EPUB --> E["One chapter per note + cover"]
```

- **Export HTML**
  - Theme styles: Simple (no sidebar or navigation bar), Basic, GitHub-like, Steampunk; the last three each come as "sidebar + content" (everything continuous) and "sidebar + content switching" (one note at a time). Styles can be duplicated and customized (built-in ones use CSS variables such as `--bg`, `--fg`, `--accent`).
  - Page features (depending on style): navigation bar, full-text search (previous/next result, jump to number, highlighting), content language switching (same-named notes with language suffixes such as `name.zh-TW.md` and `name.en.md` are combined), light/dark/auto theme with transition, sidebar button position (including free dragging), auto-collapse sidebar on content click, image lightbox (wheel or pinch zoom), switchable tree lines and icon styles.
  - Attachments: images, video and audio can be **embedded** (base64, so the HTML works on its own); attachments not exported remain clickable links. For links to notes outside the export, either show "This file is not included in the export" or link to the original; linked notes can also be exported.
  - Merged export: folders can be headings, or overview pages (clicking a folder in the sidebar shows all its notes).
- **Export MD/EPUB**
  - Markdown: separate export can keep the folder structure; merged export can keep each note's YAML properties (otherwise removed). Used images, video, audio and other files can be copied to an attachment folder with links rewritten.
  - EPUB: each note becomes a chapter (images included; video and audio are not). Separate export = one book per note, merged export = one book. Set the author and a **cover image** (recommended 1600 × 2560 px, ratio 5:8, at least 625 × 1000 px; drag, scale and rotate after choosing).
- Settings cover the default output folder, opening after export, handling existing files, and highlighting new items.

### Image editor
Choose "Edit image" in the context menu of attachment management or the file manager. Several images can be loaded at once; most edits apply to all ticked images.

| Category | Tools |
| --- | --- |
| Transform | Crop (rectangle, ellipse, custom polygon, **inverse crop**, same size at different positions), rotate and flip, **Resize & upscale** (resize, high-quality upscale, AI super-resolution), extend canvas |
| Adjust | Brightness, contrast, exposure, temperature, tint, hue, saturation, lightness, color channels, colorize, replace color |
| Effects | Blur, mosaic, pixelate, mirror symmetry, color reduction (dithering) and more |
| Annotate | Brush, highlighter, eraser, text, arrows and shapes, **number markers** (renumberable in order), **watermark** (add text or image watermarks, or remove them), borders |
| Background | **Background removal**: color/edge detection, or your own AI (HTTP API or local `.onnx` model, see below) |
| Stitch and split | Horizontal/vertical stitching, grid, **custom layout** (draw cells on the preview, rectangles and various shapes), split into pieces |
| Compose and stack | Layer blend modes, layer position and order, automatic canvas expansion |
| Output | Save the current or ticked images, overwrite or save as new, format and quality, **target size (KB)**, color-reduced PNG-8, **make GIF**, copy to clipboard |

- Transform operations first show a "not yet converted" preview and take effect on apply, with undo and redo; stitch, compose and split previews **update live**.
- Custom collages can be saved as templates; delete with the ✕ at the top right of the thumbnail (asks first).
- **AI features (background removal, super-resolution, watermark removal) neither connect nor download by default**: enter your own HTTP API address or choose a local `.onnx` model in "AI settings". Local ONNX models load the ONNX runtime from jsDelivr and need desktop; the plugin never downloads models automatically.

### Tab bar and tab manager
Settings → "Tab bar".

- **Position**: top, bottom, left or right; side bars can show icons only, with adjustable width.
- **Frames for split note areas**: one frame color per pane (pane 1 color 1, pane 2 color 2, cycling beyond that); side tab bars can be divided by pane, each segment using its pane's color.
- **New tab**: a new empty tab can show Obsidian's default or a chosen note; the position of new and duplicated tabs is configurable; apply to this plugin's menus only or to all new tabs.
- **Closing a tab**: return to the last used, left or right tab, or keep Obsidian's default.
- Show the path below the tab bar (folder path before the note title); click to locate, double-click to rename.
- **Show on hover**: the tab bar and the title bar below it (back/forward, title and path) can auto-hide and slide out at the edge; choose "float over" or "push content", and set the hide delay.
- Tab bar background color (empty uses Obsidian's sidebar color) and buttons to toggle the left and right sidebars.
- **Scroll buttons** (on by default): left/right buttons beside the tab bar, up/down for side bars; the mouse wheel also scrolls. Can be turned off; not used in overflow display.
- **Tab manager** (on by default): the button on the tab bar and "Tab manager" in the tab context menu; can be turned off entirely.
- **Tab display** (top/bottom tab bars only):
  - **Responsive** (default): Obsidian's original style, titles shrink when there are many tabs.
  - **Full**: every tab shows its full title; use the wheel or scroll buttons when they do not fit; switching or creating a tab scrolls it into view.
  - **Overflow**: tabs that fit are shown in full, filling the bar, and the rest go into a "More" menu (the button shows the count); the active tab always stays. "Maximum tabs shown" 0 means fill the bar; any other number is the limit.
  - **Dynamic truncation**: inactive tabs have a fixed width (adjustable, default 110 px) truncated with …, only the active tab shows its full title, which follows your clicks.
- **Tab manager** window: search tab titles; select all/none; pin, bookmark (Obsidian's Bookmarks core plugin), split right/down, move to a new window, close selected/others/to the right, locate in the file manager; each tab can be moved "to top / bottom / this number" and shows whether it is loaded.

### Sorting
- Default (Obsidian), manual, name A→Z / Z→A, edited new→old / old→new, created new→old / old→new. Name sorting supports **Chinese numerals** (`第二章` comes before `第十章`).
- **Folder position**: top, bottom, or mixed by name with files of the same name.
- Manual sort: up, down, out a level, in a level, pin, drag, and reset (with confirmation). "Sort this folder…" reorders by name or time, optionally including all subfolders.

### Displayed information
- Folders: file count (choose which extensions count, optionally recursive) and subfolder count (shown as "19 files · 1 folder"); files: extension, creation time, **modification time**, size; plus chosen **YAML properties**.
- **Element appearance and position**: each element (file name, folder name, extension, creation time, modification time, size, statistics, YAML info) has its **own** position (after the file name, below it, far right of the row), color and behavior when space runs out (keep, shrink to …, wrap). Extension, creation time, modification time, size, statistics and YAML info can also each choose a **style**: follow default, plain text, or box (rounded, bordered in the item's color). "Info style" is the default for items set to "follow default".
- **Custom sort position**: drag items or right-click them to reorder; line 1 is the file name's line, other lines are below it. The per-element "position" settings are not used in this mode.
- Name display: truncate with …, show in full with wrapping, or in full without wrapping (scroll horizontally); text size follows Obsidian by default.
- Size format: automatic unit, or custom unit / decimals / base.
- Hover shows modification and creation times; right-click "Properties…" shows size, times and folder totals, with a copy button on each row.
- **Focus on the current note's path**: only that path stays normal and others are dimmed; optionally keep the paths of notes linked with it. "Follow to the note's location automatically" is on by default (also in the toolbar button menu); the button is left of the activity log button.

### Opening files
- Single click opens; or turn that off and use the open symbol next to the file.
- Open in the current or a new tab; the context menu offers open, open in a new tab to the right, open to the right (split), open in a new window, show in folder and **Open with another app…** (desktop).
- Clicking a folder only selects it, and only the arrow expands/collapses (configurable). "Expand all / collapse all" can be merged into one cycle button, with an exclusion list.
- **Locate from a tab**: tab context menu → "Locate in Focus File Manager"; or click the file name below the tab bar (double-click renames).
- When the file manager opens and each time you switch notes, it can scroll and expand to the current note (on by default).

### Marks and highlights
- Open marks: one for the visible file and one for files in background tabs; symbol, icon or emoji and color are customizable. The open icon can "float over the file" or "follow the file info order".
- Pin marks, and **sync with Obsidian bookmarks**.
- **Highlight background and highlight box** (Settings → General):

| Item | Default |
| --- | --- |
| Background highlight after adding items (right-click create, batch create, after export) | On |
| Highlight box for selection windows (file manager, context menu, dialogs) | Off |
| Highlight box for selected items | Off |
| Highlight background for selected items | On |

  Each has a color setting; an empty color follows the theme accent, and the color is greyed out when the toggle is off.

### Creating files
- Context menu "**Create here**": note, folder, Base, canvas, template daily note, plus "Batch create here…" and "Custom structure…". On a folder it creates inside it; on a file in manual sort it can create above or below. The new item can be located automatically.
- Template daily notes: several daily note template paths (files or folders) and a file name format.
- "New…" context items added by other plugins (such as Excalidraw) appear automatically.

### Hide / exclude files
- Context menu "Hide / unhide (exclude)"; the list can be edited in settings (names, paths and wildcards).
- The eye button toggles excluded items: hidden by default, dimmed when shown. Exclusion affects only the file manager, not the Focus Zone.

### Context menu management
Settings → "Context menu management".

```mermaid
flowchart LR
    A["Choose the menu to edit<br/>File / Tag / Property / Attachment management"] --> B["List (numbered items)"]
    B --> C["Toggle"]
    B --> D["Change icon"]
    B --> E["Move to a specific location…"]
    B --> F["Move into / add submenu"]
    B --> G["Separator<br/>(a line; move, remove, add)"]
    B --> H["Export / import JSON"]
```

- The four management areas **each have their own** menu settings.
- Each item can be toggled, moved, given another icon, or placed with "**Move to a specific location…**" from a preview list. Separators are drawn as a line and can be moved, removed and added.
- The list shows both **built-in Obsidian functions** and items **added by other plugins** (with their source). Other plugins' items appear after you have right-clicked once, or press "Scan for other plugins' items"; "Show items added by other plugins" can be turned off.
- **Submenus**: custom name and icon, nestable, individually enabled; when disabled, their functions return to the original menu; hovering expands them.
- **Export/import menu settings**: save order, toggles, icons and submenus as JSON (all four menus together) for backup or sharing.

### Keyboard control and Vim-style keys
Settings → "Keyboard control".

- **Focus and section switching**: a hotkey moves keyboard focus to the file manager (for example `Alt+1`); inside it, `Tab`/`Shift+Tab` go to the next/previous section (toolbar, search box, list…); `Shift+1`…`Shift+5` switch panels (file manager, tags, properties, attachments, activity log); focus can move to windows opened from the context menu, and `Alt+Q` closes the topmost one (Windows reserves `Win+Q`, hence the default). All hotkeys are customizable; empty disables.
- **Vim-style keys**: follow Obsidian's Vim setting (default), always on or off. Default keys:

| Key | Action |
| --- | --- |
| `j` `k` `h` `l`, arrows | Down, up, collapse or go to parent, expand or open |
| `gg` `G`, `3G` | First item, last item, 3rd item |
| `Ctrl+d` `Ctrl+u` | Half page down, up |
| `Enter` `t` `s` | Open, open in new tab, open to the right |
| `zo` `zc` `zR` `zM` | Expand, collapse, expand all, collapse all |
| `v` `V` `Space` `Esc` | Visual mode, select all, mark/unmark current item, cancel |
| `yy` `dd` `p` `P` | Copy, cut (delete in tag and property management), paste, paste above |
| `D` `r` `a` `A` | Delete, rename, new note, new folder |
| `J` `K` | Move down, up in manual sort |
| `yp` `yn` | Copy path, copy name |
| `m` `L` `/` | Merge tags, lock or unlock, search (tag management) |
| `Ctrl+w w` | Back to the note editor |
| `.` | Open context menu |
| `?` | Show key help |

  Commands accept a count (`5j`), and keys like `gg` and `dd` are typed in sequence (the wait is adjustable). Typing in input boxes is not intercepted. In the "Key mapping table" you can add, remove, restore defaults, or press "Record" and hit the key you want; it can also read `.obsidian.vimrc` (`nmap` `nnoremap` `map` `noremap` `unmap` `let mapleader`, key-to-key mappings only).
- **yazi-like key mode** (optional): `h j k l` move, `Space`/`v` select, `y` copy, `x` cut, `p` paste, `d` delete, `r` rename, `a` create, `m` context menu, `/` search, `Tab` switch section, `~` help; works in the file manager, tag, property and attachment panels.
- **Key to open the context menu** (default `Alt+M`) for the selected item.

### Appearance and themes
- Uses Obsidian's native style classes and tree structure, so themes and CSS snippets apply directly; indentation and expand icon position are determined by the theme ("Indent guides": follow theme / plugin style / none).
- Expand icons and folder and file icons (by file type or extension) can be replaced with icon names or emoji; the built-in picker has categories, "All" and search.
- Each item can have an icon, text color, background color and opacity; several appearance templates can be saved.
- Indent guides (plugin style): toggle, color, opacity, thickness, indent distance, built-in templates (including "tree lines"), custom CSS, export/import.
- Folder expand animations: vertical slide, waterfall, fade, zoom in, slide from left, flip; each has its own parameters, and long lists animate only the first rows so large folders stay smooth.
- Color picker: HEX/RGB/color name input, common and custom colors, screen eyedropper.

### Languages
- Built in: English, 繁體中文, 簡體中文, 日本語, Deutsch, Русский. Follows the system language by default, falling back to English.
- Traditional Chinese is the primary maintained language (terms follow 「文件夾、文件、文件名、擴展名、庫、搜索、插件、窗口、添加」); Simplified Chinese and Japanese are machine translated, and all three have the same number of strings; German and Russian cover only a little over 10% of strings (the rest show in English). Machine translations may be inaccurate.
- You can export an English template JSON, translate it and import it; imported languages are shown by file name and can be removed.

## How to use

### Switching layouts and panels
1. Click the layout button (cycle button) on the toolbar for the next layout; the "Tag", "Property" and "Attachment management" buttons on the right switch the left pane, and clicking again returns to the file manager.
2. To put a management panel in its own tab, click the **＋** at the far right of the panel's first row, or use the "Open … in a tab" command.
3. To decide what goes left and right: Settings → set "File manager area style" to "Custom panes".

### Organizing tags
1. **Rename**: double-click a tag name (or select it and press F2). Renaming a parent tag renames its nested tags too.
2. **Merge**: select tags → context menu "Merge tags…". Enter an existing tag to merge into it, or a new name to rename and merge; then choose whether the merged tags in notes are "replaced with the new tag name", "deleted entirely" or "only the # removed".
3. **Delete**: context menu "Delete tag…", choose "delete entirely" or "only remove the #".
4. **Search**: "Search (include) / Search (exclude)" jumps to Obsidian's search; to combine conditions, use "Add to search conditions" and then "Run search".
5. **Remove duplicate tags**: press the button in the first row, adjust the similarity threshold, choose one tag to keep in each group, then "Merge" or "Delete".
6. Locked tags are not changed by any of the above.

### Organizing properties
1. Select properties (`Ctrl`/`Shift`, or "Enter selection mode") → context menu to batch change type, rename, delete, copy or add values.
2. Expand a list property and right-click a value to rename or delete it (all notes are updated).
3. "Create property" predefines a property with a type; "Create folder" categorizes properties, so "Batch edit YAML" can filter by folder.

### Batch rename
1. Select files (or folders) → context menu "Batch rename…".
2. Pick an operation under "Edit format" and fill in the settings; the preview below updates live.
3. Press "Convert" to add it to the pending steps, then add more if needed (for example, "Remove name format" to strip old numbers, then "Name format/numbering" to add new ones).
4. Use the row checkboxes, select all/none/invert or keywords to decide which files change.
5. Press "Apply". Frequently used step combinations can be saved with "Save as template".

```mermaid
flowchart LR
    A["Edit format<br/>(one of five)"] -- Convert --> B["Pending steps<br/>(↑↓, ✎, ✕)"]
    B -- add another step --> A
    B --> C["Preview<br/>(tick files to change)"]
    C -- Apply --> D["Files renamed"]
    B -- Save as template --> T["Template"]
```

### Batch edit YAML
1. Select files (or folders) → context menu "Batch edit YAML…".
2. Switch between "Add / Edit / Delete / Sort properties" at the top and choose the scope.
3. **Add properties**: one name per line, or `name=value`; choose the value type and whether existing properties are skipped, overwritten or merged into a list.
4. **Value scope**: "Follow scope" needs one input; "Enter each value separately" gives each file its own value.
5. Press "Convert" to queue the operation, check the preview or source comparison on the right, then press "Apply" to write.

### Moving files by tag / YAML
1. Select files or folders → context menu "Move files by tag…" or "Move files by YAML…".
2. Set include/exclude conditions (date and date-time types support ranges); matching files are listed live and can be unticked.
3. Enter or choose a destination and press "Move"; a missing destination is created, and files with the same name are skipped, not overwritten.

### Mounting an external folder
1. Settings → "External paths" → "Add external path", and enter a local folder, drive or network share (for example `D:\Novel`, `\\NAS\media`).
2. Press "Save": the plugin creates an `External/<display name>` link in the vault; if it does not appear at once, wait a moment or reload Obsidian.
3. Use it like any other vault folder; the small link icon after the name marks it as an external link.
4. To stop showing it: context menu "Unmount external folder", or turn off the path's toggle in settings. External files are not touched.
5. When a disk or NAS is offline the link stays but cannot be opened; it recovers once reconnected. To check, press "Recheck mounts" next to the external paths heading.

### Setting up automatic backup
1. Settings → "Automation" → "Add rule", rule type "Backup".
2. Add sources under "Folders/files to back up" (vault or external paths), choose the destination under "Backup path", and press "Check whether this location is valid".
3. Choose the mode (semi-automatic/automatic), check interval and handling of existing backups.
4. Check results in the "Log" tab of the activity log; you can also run it with "Back up all once now".

### Exporting web pages
1. Select notes or folders in the file manager → context menu "Export HTML…".
2. Choose separate or merged export, a theme style (Simple / Basic / GitHub-like / Steampunk), and whether attachments are embedded or linked.
3. Check with "Preview first note", then press "Export".

### Customizing the context menu
1. Settings → "Context menu management", choose which area's menu to edit.
2. Each row: toggle, change icon, move into a submenu, move to a specific location, move up/down.
3. "Add submenu" creates a submenu; items added by other plugins and by Obsidian are in the list too.
4. "Restore default order and toggles" also clears custom icons, separators and submenus.

### Adjusting columns
- Right-click a header or cell in tag, property or attachment management → "Column format…": left/center/right alignment, custom offset, wrapping, auto-fit width (this column / all), custom width, reset.
- Drag the dividers between columns to resize them.

## Commands

| Command | Description |
| --- | --- |
| Open Focus File Manager in sidebar | Opens in the sidebar |
| Open Focus File Manager in main area | Opens in the main area |
| Show file manager only / Focus Zone only / both / cycle | Switch layouts (no default hotkeys; set your own) |
| Show file manager / tag management / property management in left pane | Switch the left pane content |
| Open tag management / property management in a tab | Open the panel in a new tab |
| Focus file manager / focus note editor | Move focus to the file manager, or back to the most recent note |
| Toggle focus between note and file manager | One hotkey to switch back and forth |
| Run automation check now | Manually trigger the automation rule check |

## Installation

**Manual:** download `main.js`, `manifest.json` and `styles.css` from the latest [release](../../releases), put them in `<vault>/.obsidian/plugins/focus-file-manager/`, then enable the plugin in settings.

**BRAT:** add this repository's URL in the BRAT plugin.

Open it from the ribbon icon or the command palette ("Open Focus File Manager in sidebar / main area").

## Notices

- **No telemetry, no fees, and no connections on its own.** Only these features connect, and only when you actively use them:
  - **WebDAV external paths**: connect to the server you enter.
  - **Image editor AI features**: connect only if you entered an HTTP API in "AI settings" (images are sent to that address) or chose a local ONNX model (the ONNX runtime is loaded from jsDelivr); the plugin never downloads models automatically. If you do not use these features, nothing connects.
- **Mounting an external folder** creates a link in the vault (no files are copied): files in the link are the real external files, so deleting or modifying them in the vault deletes or modifies the external files. The plugin prevents deleting the whole mounted folder but cannot restrict operations on the files inside.
- Files outside the vault are touched only when you act: cross-vault copy/cut/paste (uses the system clipboard and a small file `obsidian-ffm-clipboard.json` in the operating system's temp folder), external paths (WebDAV), automation move and backup, exporting/importing style or language files to absolute paths, "Show in folder" and "Open with another app".
- **Tags, properties, YAML, batch add content, merge/split, moving files and automation rules directly modify or move your files.** Back up your vault first, and check the preview before large changes.
  - Renaming, merging and deleting tags modifies `#tag` in note bodies and `tags` in frontmatter (frontmatter tags are rewritten as a list); `#text` inside code blocks is not a tag and is left alone.
  - Batch YAML edits and property rename/delete/add value write through Obsidian's frontmatter interface, which may discard YAML comments and original formatting.
  - Tag notes, locks, folders and "last used", and attachment tags, descriptions and categories, are stored only in plugin settings, not in notes.
  - External path passwords saved as "plain text" are stored as is in plugin data (`data.json`); "encrypted" or "enter each time" is recommended.
- "Move" automation rules may move files away from their original place; for important rules, run them semi-automatically for a while first.
- A few undocumented Obsidian internals are used (core Bookmarks plugin, hotkey settings page, core Search plugin, property type settings, file menu event handler list, tab closing and tab bar structure), which may change between Obsidian versions.
- To list items other plugins add to the context menu, the plugin calls their registered file menu handlers when you right-click, only reading the items they add; the original function runs only when an item is clicked.
- "Last modified time" (off by default), when enabled, writes a property into the frontmatter of notes you edit.
- Mobile is still experimental: cross-vault features, mounting local external folders and local ONNX models are desktop only, and touch screens do not support dragging.

## Feedback

For problems or suggestions, please [open an issue](https://github.com/yuri55448/Focus-File-Manager/issues) on the GitHub project. Including your Obsidian version, plugin version, theme and reproduction steps (or screenshots) makes it easier to handle.
