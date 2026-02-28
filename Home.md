---
created: 2026-01-17T11:40:57+01:00
icon: LiMap
---

Updated February 28, 2026

# Index

- **Forks and contributions** - this page
- **Notebook Navigator backlog** - this page
- [[[Custom CSS](https://github.com/johansan/notebook-navigator/wiki/Home/Custom%20CSS)]] - Handy CSS snippets to make Notebook Navigator work better with some themes.

# Forks and contributions (please read this first)

Notebook Navigator is actively maintained and changes quickly. If you plan to spend significant time on a fork, be aware that:

- I do not provide support for forks (bugs, feature requests, merge coordination, or troubleshooting).
- Forks of an actively maintained plugin are generally not accepted in the Obsidian Community Directory. In practice, directory forks are only considered in limited cases (abandoned original, full rewrite, or original author approval), per Obsidian staff guidance.
- There is a high chance that features implemented in a fork will be implemented upstream soon, making the fork effort redundant.
# SDK Features I would like to see in Obsidian

- **Batch operations**, being able to move or delete multiple files at once. Currently Obsidian only supports single-file operations through the API, so when multi-selecting files and deleting them they are removed one at the time. I would very much like to see multi-file operations in the API.
- **Font scaling information**. Right now I have to add HTML probes during startup on Android to measure font scaling before the REACT view appears. Capacitor has a text zoom function and exposing it to plugins would be great. https://capacitorjs.com/docs/apis/text-zoom
- **Options to set default file explorer**. Basically being able to register a plugin as file explorer, and then pick the default one to use. Would affect clicking on breadcrumbs etc within Obsidian. Much better solution than me trying to monkey patch the entire Obsidian UI. Posted as official feature request at: https://forum.obsidian.md/t/set-default-file-explorer-internal-or-plugin-like-notebook-navigator/108593
- **Show files in the .trash folder** - There are many reasons for not showing a "🗑️ Trash" folder in Notebook Navigator. Files in Obsidian trash folder are not TFile / TFolder references and has to be read like an external folder. This means we will receive no file update events from Obsidian and have to manage everything within this folder manually. If Obsidian in the future adds support for the .trash folder to the Vault so files in it are indexed and events are firing then it would be extremely simple to add a "🗑️ Trash" folder to view and undelete files, so users do not have to go to the file explorer navigating a hidden folder.
- **Expose the Page preview core plugin as SDK**. Being able to render a page preview thumbnail through API like the "Page preview" core plugin. Would make it possible for plugins to show page previews too.

# Features that will not be added in the near future

### Core Architecture
- **Mixed folders and files in same pane** - To implement this I would have to create a new root container, basically an entire new user experience. It's a massive task and I am not even sure it would make sense to have this in the same plugin. Currently this is not my main focus, but I might look into this in the future.
- **Monkey-patching or DOM-hacks** - I will avoid features that hack into the Obsidian editor internals. Main reason is I do not want to spend my time debugging plugin conflicts and race conditions or patching internal Obsidian changes.
- **Separate zoom levels for navigation and list pane** - Not technically possible, I can only set one zoom level for the plugin

### Navigation Pane
- **Drag folders to Obsidian canvas documents** - See https://github.com/johansan/notebook-navigator/issues/555. The problem is the way this works within Obsidian. Obsidian builds the entire payload in the drag-target. A better solution would have been to just drag the folder name and then allow Canvas to traverse and ge the notes. But this is not how it's done. Implementing this means Notebook Navigator would have to traverse the entire folder tree when users start dragging, filtering for hidden folders and notes, and builds a stringified list of notes. It scales very poorly.

### List Pane
- **Virtual folders**. Same as Custom file order - the entire folder contents have to be saved to the synced settings file - it doesn't scale well and limits would have to be put in place like max files per folder and max number of folders. See this FR for more details: [[Virtual folders](https://github.com/johansan/notebook-navigator/issues/636)](https://github.com/johansan/notebook-navigator/issues/636)

### Obsidian Editor Integration (Out of Scope)
- [[Show NN tag colors in Obsidian editor tags](https://github.com/johansan/notebook-navigator/issues/287)](https://github.com/johansan/notebook-navigator/issues/287)
- [[Sync editor tag colors with Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/280)](https://github.com/johansan/notebook-navigator/issues/280)
- [[Tag nodes in Graph view inheriting color set by NoteBook Navigator](https://github.com/johansan/notebook-navigator/issues/562)](https://github.com/johansan/notebook-navigator/issues/562)
- [[Hook into Obsidian breadcrumbs for NN navigation](https://github.com/johansan/notebook-navigator/issues/277)](https://github.com/johansan/notebook-navigator/issues/277)
- [[Make Obsidian breadcrumbs open Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/306)](https://github.com/johansan/notebook-navigator/issues/306)
- [[Click tag in editor to reveal in Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/177)](https://github.com/johansan/notebook-navigator/issues/177)
- [[Automatically collapse (or open or leave as previous) YAML Properties when opening a Note](https://github.com/johansan/notebook-navigator/issues/603)](https://github.com/johansan/notebook-navigator/issues/603)
- [[Allow cancelling default openFile behavior for custom view compatibility](https://github.com/johansan/notebook-navigator/issues/643)](https://github.com/johansan/notebook-navigator/issues/643)
- [[Notebook Navigator homepage option to open Workspace or another plugin](https://github.com/johansan/notebook-navigator/issues/792)](https://github.com/johansan/notebook-navigator/issues/792)

# Notebook Navigator backlog

## Overall Interface

### Startup & Navigation
- **Startup Options**
  - [[Always start in specific folder or root](https://github.com/johansan/notebook-navigator/issues/186)](https://github.com/johansan/notebook-navigator/issues/186)

### Layout Options
- **Pane Layout**
  - [[Flip dual panel layout (folder pane on right)](https://github.com/johansan/notebook-navigator/issues/85)](https://github.com/johansan/notebook-navigator/issues/85)
  - [[Auto-hide list pane when clicking main view](https://github.com/johansan/notebook-navigator/issues/246)](https://github.com/johansan/notebook-navigator/issues/246)

### Banner & Themes
- **Banner**
  - [[Dynamic banner from note/folder property](https://github.com/johansan/notebook-navigator/issues/427)](https://github.com/johansan/notebook-navigator/issues/427)
  - [[Command to toggle banner on/off](https://github.com/johansan/notebook-navigator/issues/432)](https://github.com/johansan/notebook-navigator/issues/432)
- **Colors & Themes**
  - [[RGBA value input fields (R, G, B, A) not only HEX](https://github.com/johansan/notebook-navigator/issues/434)](https://github.com/johansan/notebook-navigator/issues/434)
  - [[Make text font size themable](https://github.com/johansan/notebook-navigator/issues/230)](https://github.com/johansan/notebook-navigator/issues/230)
  - [[Add Obsidian theme colors to color picker](https://github.com/johansan/notebook-navigator/issues/685)](https://github.com/johansan/notebook-navigator/issues/685)

### Visual & Behavior
- **Icons**
  - [[Add synced favorite icons to the icon picker (save/remove favorite icon)](https://github.com/johansan/notebook-navigator/issues/544)](https://github.com/johansan/notebook-navigator/issues/544)
  - [[Custom icons from SVG images](https://github.com/johansan/notebook-navigator/issues/284)](https://github.com/johansan/notebook-navigator/issues/284)
  - [[Import custom SVG icons](https://github.com/johansan/notebook-navigator/issues/261)](https://github.com/johansan/notebook-navigator/issues/261)
  - [[Add Dashboard Icons pack](https://github.com/johansan/notebook-navigator/issues/396)](https://github.com/johansan/notebook-navigator/issues/396)
  - [[Add selfhst/icons pack](https://github.com/johansan/notebook-navigator/issues/397)](https://github.com/johansan/notebook-navigator/issues/397)
  - [[Support for using Nerd Fonts as a source for icons](https://github.com/johansan/notebook-navigator/issues/525)](https://github.com/johansan/notebook-navigator/issues/525) 
  - [[regex-based colors and icons](https://github.com/johansan/notebook-navigator/issues/860)](https://github.com/johansan/notebook-navigator/issues/860)
- **Modals**
  - [[Explicitness on link syntax rename](https://github.com/johansan/notebook-navigator/issues/598)](https://github.com/johansan/notebook-navigator/issues/598)
- **Menus**
  - [[Ability to tailor context menu](https://github.com/johansan/notebook-navigator/issues/591)](https://github.com/johansan/notebook-navigator/issues/591)
  - [[Custom/External Right-Click Menu Entries](https://github.com/johansan/notebook-navigator/issues/775)](https://github.com/johansan/notebook-navigator/issues/775)
- **Other Features**
  - [[Open with external program menu option](https://github.com/johansan/notebook-navigator/issues/213)](https://github.com/johansan/notebook-navigator/issues/213)
  - [[Undo move and tag changes with Ctrl+Z](https://github.com/johansan/notebook-navigator/issues/223)](https://github.com/johansan/notebook-navigator/issues/223)
  - [[Optional section showing currently open notes](https://github.com/johansan/notebook-navigator/issues/381)](https://github.com/johansan/notebook-navigator/issues/381)
  - [[Allow moving of toolbar buttons](https://github.com/johansan/notebook-navigator/issues/863)](https://github.com/johansan/notebook-navigator/issues/863)

### Settings
**Filters**
  - [[Use ! as a prefix in filters to re-include hidden files/tags/folders](https://github.com/johansan/notebook-navigator/issues/724)](https://github.com/johansan/notebook-navigator/issues/724)
**Finding things**
  - [[Search bar in plugin settings](https://github.com/johansan/notebook-navigator/issues/472)](https://github.com/johansan/notebook-navigator/issues/472)

## Navigation Pane

### Overall structure
- [[Visual interleaving of tags and folders in the navigation pane](https://github.com/johansan/notebook-navigator/issues/769)](https://github.com/johansan/notebook-navigator/issues/769)

### Folders
- **Organization**
  - [[Reorder vault profiles](https://github.com/johansan/notebook-navigator/issues/495)](https://github.com/johansan/notebook-navigator/issues/495)
  - [[Multi-select support for folders](https://github.com/johansan/notebook-navigator/issues/291)](https://github.com/johansan/notebook-navigator/issues/291)
  - [[Support for pinning subfolders to the top in folders](https://github.com/johansan/notebook-navigator/issues/928)](https://github.com/johansan/notebook-navigator/issues/928)
  - [[Color-based folder filtering system](https://github.com/johansan/notebook-navigator/issues/292)](https://github.com/johansan/notebook-navigator/issues/292)
  - [[Add "Auto Collapse Folder" mode for folder navigation](https://github.com/johansan/notebook-navigator/issues/465)](https://github.com/johansan/notebook-navigator/issues/465)
- **Sorting & Display**
  - [[Default sorting settings for top-level and sub-folders](https://github.com/johansan/notebook-navigator/issues/290)](https://github.com/johansan/notebook-navigator/issues/290)
  - [[Search/filter folders in navigation pane](https://github.com/johansan/notebook-navigator/issues/293)](https://github.com/johansan/notebook-navigator/issues/293)
  - [[Hover over folder to search contents](https://github.com/johansan/notebook-navigator/issues/745)](https://github.com/johansan/notebook-navigator/issues/745)
  - [[Descending folder sorting Z to A](https://github.com/johansan/notebook-navigator/issues/757)](https://github.com/johansan/notebook-navigator/issues/757)
  - [[Custom Folder Styling Based on Substring Rules](https://github.com/johansan/notebook-navigator/issues/816)](https://github.com/johansan/notebook-navigator/issues/816)
  - [[Custom Folder Icons Based on Substring Rules](https://github.com/johansan/notebook-navigator/issues/815)](https://github.com/johansan/notebook-navigator/issues/815)
- **Navigation**
  - [[Back and forward button anywhere on the navigator panel](https://github.com/johansan/notebook-navigator/issues/481)](https://github.com/johansan/notebook-navigator/issues/481)
  - [[Sub-setting for "Auto-reveal active note" to behave the same as the "Reveal File" command - always expanding to the exact folder or tag](https://github.com/johansan/notebook-navigator/issues/743)](https://github.com/johansan/notebook-navigator/issues/743)
- **Commands**
  - [[Add command: Duplicate folder](https://github.com/johansan/notebook-navigator/issues/441)](https://github.com/johansan/notebook-navigator/issues/441)
  - [[Add command: Rename folder](https://github.com/johansan/notebook-navigator/issues/441)](https://github.com/johansan/notebook-navigator/issues/441)

### Folder Notes
- **Display Options**
  - [[Show folder notes in subfolders when descendants is off](https://github.com/johansan/notebook-navigator/issues/288)](https://github.com/johansan/notebook-navigator/issues/288)
  - [[Display Folder Notes in parent folders without showing other descendant notes](https://github.com/johansan/notebook-navigator/issues/819)](https://github.com/johansan/notebook-navigator/issues/819)
  - [[Support folder notes in parent folder location](https://github.com/johansan/notebook-navigator/issues/387)](https://github.com/johansan/notebook-navigator/issues/387)
  - [[Allow custom name field in folder note for display name](https://github.com/johansan/notebook-navigator/issues/579)](https://github.com/johansan/notebook-navigator/issues/579)
- **Organization**
  - [[Allow folder notes with the same name as the folder in the parent folder](https://github.com/johansan/notebook-navigator/issues/624)](https://github.com/johansan/notebook-navigator/issues/624)
- **Commands**
  - [[Convert to folder note + move all backlinks into this folder](https://github.com/johansan/notebook-navigator/issues/777)](https://github.com/johansan/notebook-navigator/issues/777)

### Tags
- **Tag Management**
  - [[Support batch tag manipulation](https://github.com/johansan/notebook-navigator/issues/497)](https://github.com/johansan/notebook-navigator/issues/497)
  - [[Create note inside a tag (like folder creation)](https://github.com/johansan/notebook-navigator/issues/344)](https://github.com/johansan/notebook-navigator/issues/344)
  - [[Group all individual tags that have no child tags together, just like grouping without any tags?](https://github.com/johansan/notebook-navigator/issues/718)](https://github.com/johansan/notebook-navigator/issues/718)
- **Tag Navigation**
  - [[Tag filtering tree in list pane](https://github.com/johansan/notebook-navigator/issues/313)](https://github.com/johansan/notebook-navigator/issues/313)
  - [[Search field for tags in the sidebar](https://github.com/johansan/notebook-navigator/issues/622)](https://github.com/johansan/notebook-navigator/issues/622)
  - [[Searching for nested tags should "open" up the path to the nested tag](https://github.com/johansan/notebook-navigator/issues/799)](https://github.com/johansan/notebook-navigator/issues/799)
- **Tag Display**
  - [[Enable tag "aliases" in the tag tree view](https://github.com/johansan/notebook-navigator/issues/582)](https://github.com/johansan/notebook-navigator/issues/582)
  - [[Only show tags present in current folder](https://github.com/johansan/notebook-navigator/issues/558)](https://github.com/johansan/notebook-navigator/issues/558)
- **Tag Notes**
  - [[Implement "tag notes" like Tag Wrangler](https://github.com/johansan/notebook-navigator/issues/446)](https://github.com/johansan/notebook-navigator/issues/446)

### Shortcuts & Recent Files
- **Shortcuts**
  - [[Add small clickable icon links in shortcuts section](https://github.com/johansan/notebook-navigator/issues/450)](https://github.com/johansan/notebook-navigator/issues/450)
  - [[Add groups to shortcuts](https://github.com/johansan/notebook-navigator/issues/726)](https://github.com/johansan/notebook-navigator/issues/726)
- **Recent Files**
  - [[Sync recent files between mobile and desktop](https://github.com/johansan/notebook-navigator/issues/697)](https://github.com/johansan/notebook-navigator/issues/697)

### Calendar
- [[Weekly/Monthly/Yearly notes](https://github.com/johansan/notebook-navigator/issues/714)](https://github.com/johansan/notebook-navigator/issues/714)
- [[Allow calendar to be displayed above the navigation pane instead of below](https://github.com/johansan/notebook-navigator/issues/853)](https://github.com/johansan/notebook-navigator/issues/853)

### Smart Folders / Property-based hierarchy / Bases (Third Context Type)
- **Saved Searches & Dynamic Views**
  - [[Bases/Smart Folders like Apple Notes (saved searches)](https://github.com/johansan/notebook-navigator/issues/204)](https://github.com/johansan/notebook-navigator/issues/204)
  - [[Bases views visible under each base in navigation](https://github.com/johansan/notebook-navigator/issues/448)](https://github.com/johansan/notebook-navigator/issues/448)
  - [[Property-based navigation system](https://github.com/johansan/notebook-navigator/issues/126)](https://github.com/johansan/notebook-navigator/issues/126)
  - [[Interactive pane for connections/wikilinks/tags](https://github.com/johansan/notebook-navigator/issues/129)](https://github.com/johansan/notebook-navigator/issues/129)
  - [[API support for additional sources beyond tags and files](https://github.com/johansan/notebook-navigator/issues/518)](https://github.com/johansan/notebook-navigator/issues/518) 
  - [[Property filtering with results displayed via native Obsidian Bases](https://github.com/johansan/notebook-navigator/issues/584)](https://github.com/johansan/notebook-navigator/issues/584)
  - [[Select any frontmatter key instead of default tags](https://github.com/johansan/notebook-navigator/issues/759)](https://github.com/johansan/notebook-navigator/issues/759)

## List Pane

### File Display
- **Quick Links (Hover Actions)**
  - [[Vertical or alternative display layouts for quick links](https://github.com/johansan/notebook-navigator/issues/458)](https://github.com/johansan/notebook-navigator/issues/458)
  - [[New Quick Action buttons: Open in New Window, Right Pane, Left Pane](https://github.com/johansan/notebook-navigator/issues/641)](https://github.com/johansan/notebook-navigator/issues/641)
- **Preview & Appearance**
  - [[Ignore first line in note text preview](https://github.com/johansan/notebook-navigator/issues/249)](https://github.com/johansan/notebook-navigator/issues/249)
  - [[Customizable height for file preview cards](https://github.com/johansan/notebook-navigator/issues/262)](https://github.com/johansan/notebook-navigator/issues/262)
  - [[Large & Medium thumbnail view options](https://github.com/johansan/notebook-navigator/issues/429)](https://github.com/johansan/notebook-navigator/issues/429)
  - [[Render image previews from URL properties](https://github.com/johansan/notebook-navigator/issues/322)](https://github.com/johansan/notebook-navigator/issues/322)
  - [[Make wikilinks in preview text clickable](https://github.com/johansan/notebook-navigator/issues/130)](https://github.com/johansan/notebook-navigator/issues/130)
  - [[Support Page Preview core plugin](https://github.com/johansan/notebook-navigator/issues/232)](https://github.com/johansan/notebook-navigator/issues/232)
  - [[Add preview on hover (with ctrl/command key)](https://github.com/johansan/notebook-navigator/issues/191)](https://github.com/johansan/notebook-navigator/issues/191)
  - [[Display local graph on local link hover over](https://github.com/johansan/notebook-navigator/issues/715)](https://github.com/johansan/notebook-navigator/issues/715)
  - [['Feature Image' Icon for unsupported file types in Notes list pane](https://github.com/johansan/notebook-navigator/issues/682)](https://github.com/johansan/notebook-navigator/issues/682)
- **Icons**
  - [[Auto-icons for certain note types](https://github.com/johansan/notebook-navigator/issues/331)](https://github.com/johansan/notebook-navigator/issues/331)
  - [[Ability to Set Default Note Icon for each file type](https://github.com/johansan/notebook-navigator/issues/655)](https://github.com/johansan/notebook-navigator/issues/655)
  - [Set icons  for each file type](https://github.com/johansan/notebook-navigator/issues/638)
  - [[Allow for colors when using Icons by file name](https://github.com/johansan/notebook-navigator/issues/738)](https://github.com/johansan/notebook-navigator/issues/738)
  - [[Use tag icons for file icons](https://github.com/johansan/notebook-navigator/issues/746)](https://github.com/johansan/notebook-navigator/issues/746)
  - [[Add tag icons to the tags on notes itself](https://github.com/johansan/notebook-navigator/issues/827)](https://github.com/johansan/notebook-navigator/issues/827)
  - [[Apply tag icon and colors to notes with that tag](https://github.com/johansan/notebook-navigator/issues/865)](https://github.com/johansan/notebook-navigator/issues/865)
- **Properties**
  - [[Rules when defining custom properties for the notes list](https://github.com/johansan/notebook-navigator/issues/739)](https://github.com/johansan/notebook-navigator/issues/739)
- **File Information**
  - [[Display file size in list pane](https://github.com/johansan/notebook-navigator/issues/235)](https://github.com/johansan/notebook-navigator/issues/235)
  - [[Display aliases as a secondary smaller title in the list pane](https://github.com/johansan/notebook-navigator/issues/868)](https://github.com/johansan/notebook-navigator/issues/868)
- **Menus**
  - [[On Mac, instead of "Open in Finder" -> "Open in PathFinder"](https://github.com/johansan/notebook-navigator/issues/686)](https://github.com/johansan/notebook-navigator/issues/686)
  - [[Add a right-menu item to create folder note](https://github.com/johansan/notebook-navigator/issues/673)](https://github.com/johansan/notebook-navigator/issues/673)
- **Sorting**
  - [[Generate a note from folder contents (respecting sort order)](https://github.com/johansan/notebook-navigator/issues/768)](https://github.com/johansan/notebook-navigator/issues/768)
  - [[Drag-to-reorder that writes back to a numeric frontmatter sort field](https://github.com/johansan/notebook-navigator/issues/767)](https://github.com/johansan/notebook-navigator/issues/767)
  - [[Allow different frontmatter properties for sorting for each folder](https://github.com/johansan/notebook-navigator/issues/821)](https://github.com/johansan/notebook-navigator/issues/821)
  - [[New group option: Group by File Type](https://github.com/johansan/notebook-navigator/issues/926)](https://github.com/johansan/notebook-navigator/issues/926)

### File Management
- **Editing**
  - [[Double click a note in the list pane to rename it](https://github.com/johansan/notebook-navigator/issues/637)](https://github.com/johansan/notebook-navigator/issues/637)
- **Sorting**
  - [[Manual file sorting (drag and drop)](https://github.com/johansan/notebook-navigator/issues/197)](https://github.com/johansan/notebook-navigator/issues/197)
  - [[Manual sort in subfolders/favorites/notes](https://github.com/johansan/notebook-navigator/issues/328)](https://github.com/johansan/notebook-navigator/issues/328)
  - [[Ability to sort folder groups by most recently edited child note](https://github.com/johansan/notebook-navigator/issues/492)](https://github.com/johansan/notebook-navigator/issues/492)
- **Navigation**
  - [[Remember last selected file for each folder](https://github.com/johansan/notebook-navigator/issues/451)](https://github.com/johansan/notebook-navigator/issues/451)
  - [[Prevent already open file from opening in new tab](https://github.com/johansan/notebook-navigator/issues/143)](https://github.com/johansan/notebook-navigator/issues/143)
  - [[Keyboard navigation - open notes with ENTER](https://github.com/johansan/notebook-navigator/issues/233)](https://github.com/johansan/notebook-navigator/issues/233)
- **Pinned Notes**
  - [[Add "sticky" option to pinned notes in list pane](https://github.com/johansan/notebook-navigator/issues/500)](https://github.com/johansan/notebook-navigator/issues/500)

### Search & Filtering
- **Global search**
  - [[Ability to search for tags across vault without having to go to the root](https://github.com/johansan/notebook-navigator/issues/545)](https://github.com/johansan/notebook-navigator/issues/545)
- **Search Filter**
  - [[Make properties searchable in filter search mode](https://github.com/johansan/notebook-navigator/issues/493)](https://github.com/johansan/notebook-navigator/issues/493)
  - [Support \`path\` in Search](https://github.com/johansan/notebook-navigator/issues/565)
  - [[Search the full content, just not the title](https://github.com/johansan/notebook-navigator/issues/623)](https://github.com/johansan/notebook-navigator/issues/623)
  - [[Search for exact matches instead of substrings](https://github.com/johansan/notebook-navigator/issues/675)](https://github.com/johansan/notebook-navigator/issues/675)
  - [[Search for specific dates or date intervals](https://github.com/johansan/notebook-navigator/issues/763)](https://github.com/johansan/notebook-navigator/issues/763)
  - [[Calendar-driven search (show all notes by day/week/month)](https://github.com/johansan/notebook-navigator/issues/774)](https://github.com/johansan/notebook-navigator/issues/774)
  - [[Quick access to current-context search filters](https://github.com/johansan/notebook-navigator/issues/907)](https://github.com/johansan/notebook-navigator/issues/907)
- **Tag Filtering**
  - [[Filter by "tags in current note" command](https://github.com/johansan/notebook-navigator/issues/298)](https://github.com/johansan/notebook-navigator/issues/298)
  - [[Better tag filtering like Bear app](https://github.com/johansan/notebook-navigator/issues/341)](https://github.com/johansan/notebook-navigator/issues/341)
  - [[File filter button in list pane toolbar](https://github.com/johansan/notebook-navigator/issues/456)](https://github.com/johansan/notebook-navigator/issues/456)
  - [[“Reveal all tags” - expand all tags in search field in navigation pane](https://github.com/johansan/notebook-navigator/issues/798)](https://github.com/johansan/notebook-navigator/issues/798)
- **Search Integration**
  - [[Send note to Obsidian search plugin](https://github.com/johansan/notebook-navigator/issues/342)](https://github.com/johansan/notebook-navigator/issues/342)
  - [[Use Omnisearch Sorting for Omnisearch results](https://github.com/johansan/notebook-navigator/issues/488)](https://github.com/johansan/notebook-navigator/issues/488)

## Commands & Keyboard

### Commands
- [[Navigate to folder -> auto enter folder option when used](https://github.com/johansan/notebook-navigator/issues/822)](https://github.com/johansan/notebook-navigator/issues/822)
### Keyboard Navigation
- [[Vim keybindings for navigation/file manipulation](https://github.com/johansan/notebook-navigator/issues/250)](https://github.com/johansan/notebook-navigator/issues/250)
- [[Add hotkey "Open all notes in new windows"](https://github.com/johansan/notebook-navigator/issues/491)](https://github.com/johansan/notebook-navigator/issues/491)
- [[Setting "short codes" as filters for Navigate to Folder menu](https://github.com/johansan/notebook-navigator/issues/647)](https://github.com/johansan/notebook-navigator/issues/647)

### Mouse and keyboard combinations
- [[Add Ctrl+Alt+Click and Ctrl+Shift+Click for open to the right / next to current note](https://github.com/johansan/notebook-navigator/issues/751)](https://github.com/johansan/notebook-navigator/issues/751)

## Plugin Integration

### API Development
- [[Expose functionality to expand all folders to level 1, 2, 3](https://github.com/johansan/notebook-navigator/issues/566)](https://github.com/johansan/notebook-navigator/issues/566)
- [[Expose API for folder sorting providers](https://github.com/johansan/notebook-navigator/issues/286)](https://github.com/johansan/notebook-navigator/issues/286)

### Third-Party Plugin Support
- [[Hover Editor plugin hooks (CMD preview/float editor)](https://github.com/johansan/notebook-navigator/issues/173)](https://github.com/johansan/notebook-navigator/issues/173)
- [[Supercharged Links plugin compatibility](https://github.com/johansan/notebook-navigator/issues/91)](https://github.com/johansan/notebook-navigator/issues/91)
- [[Allow custom scripts to be ran on folder rename](https://github.com/johansan/notebook-navigator/issues/570)](https://github.com/johansan/notebook-navigator/issues/570)
- [[Support 'Advanced Canvas' Tags](https://github.com/johansan/notebook-navigator/issues/616)](https://github.com/johansan/notebook-navigator/issues/616)