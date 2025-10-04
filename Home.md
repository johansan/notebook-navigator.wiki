Welcome to the Notebook Navigator roadmap!

I will update this page once the plugin is released in the community plugin list.

### Design Philosophy: File Before App

Notebook Navigator follows a "file before app" principle: if the plugin disappears tomorrow, your vault should remain fully functional and your organizational work shouldn't be lost. This is why features like custom icons, colors, and other metadata can be read and written directly to and from your notes' frontmatter rather than stored in plugin settings. Your files own the data, not the application layer. If you switch to a different tool, script your own workflow, or the plugin becomes unmaintained, everything you've configured: every icon, every color, every piece of metadata, travels with your markdown files.

**This philosophy makes me very cautious about adding features that exist only as a layer in plugin settings**, such as manual sort orders, icon assignment rules, or metadata that lives in a separate database.

While these features can be convenient, they create lock-in and fragility. I believe the right approach is to use frontmatter properties (which you can query, script, and manipulate with any tool) rather than building parallel systems that trap your organizational decisions inside application-specific storage.

When considering feature requests, please keep this principle in mind: does this feature respect the longevity and portability of your files, or does it create dependency on the plugin itself?

### SHORT-TERM PRIORITY

Shortcuts
- [Pin folder top of navigation pane](https://github.com/johansan/notebook-navigator/issues/228#issuecomment-3312921376)
- [Add extra context for folders that can be rearranged hierarchically by dragging](https://github.com/johansan/notebook-navigator/issues/128)

<br/>

### MID-TERM PRIORITY

<br/>

### OBSIDIAN INTEGRATION

- [Show NN tag colors in tags showing in Obsidian editor](https://github.com/johansan/notebook-navigator/issues/287)

### USER FEATURE REQUESTS (IN NO SPECIAL ORDER)

Obsidian DOM hacks - hacking into the Obsidian editor
- [Keep tags shown in the editor the same color as tags in Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/280)
- [Hook into Obsidian breadcrumbs - Change so links open with Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/277)
- [Click on Obsidian breadcrumbs to take you to Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/306)
Web page

Context (folders, tags, x)
- [Bases as third category in left pane, like Apple Notes Smart Folders](https://github.com/johansan/notebook-navigator/issues/204)
- [Property-based navigation](https://github.com/johansan/notebook-navigator/issues/126)
- [An interactive pane showing connections within connections, with wikilinks or tags](https://github.com/johansan/notebook-navigator/issues/129)

Startup
- [Make NN always start in a specific folder or root folder](https://github.com/johansan/notebook-navigator/issues/186)

Navigation pane
- [Show note preview like the built-in file explorer](https://github.com/johansan/notebook-navigator/issues/191)
- [Show tag count next to "Tags" and "Favorites"](https://github.com/johansan/notebook-navigator/issues/217)
- ["Open with" external program menu option](https://github.com/johansan/notebook-navigator/issues/213)
- [Undo move and tag changes with ctrl+z](https://github.com/johansan/notebook-navigator/issues/223)
- [Custom Icons From SVG Images](https://github.com/johansan/notebook-navigator/issues/284)
- [Add default sorting setting for top-level and sub-folders in navigation pane](https://github.com/johansan/notebook-navigator/issues/290)
- [Add multi-select support for folders in navigation pane](https://github.com/johansan/notebook-navigator/issues/291)
- [Add color-based folder search/filtering system (like file tags, only for folders)](https://github.com/johansan/notebook-navigator/issues/292)
- [Add omnisearch/filter functionality to folder / tag navigation pane](https://github.com/johansan/notebook-navigator/issues/293)
- [Add visual separators between folder](https://github.com/johansan/notebook-navigator/issues/302)

Folder notes
- [Convert note into folder with foldernote](https://github.com/johansan/notebook-navigator/issues/237)

List pane
- [Manual file sorting](https://github.com/johansan/notebook-navigator/issues/197)
- [Prevent an already open file from being opened in new tab](https://github.com/johansan/notebook-navigator/issues/143)
- [Display file size in the list pane](https://github.com/johansan/notebook-navigator/issues/235)
- [Keyboard navigation - open notes with ENTER](https://github.com/johansan/notebook-navigator/issues/233)
- [Ignore first line of note text in text preview](https://github.com/johansan/notebook-navigator/issues/249)
- [Customize height of file preview cards](https://github.com/johansan/notebook-navigator/issues/262)
- [Add global setting to default all file views in SLIM appearance](https://github.com/johansan/notebook-navigator/issues/289)
- [Render image previews from image URLs in properties](https://github.com/johansan/notebook-navigator/issues/322)

Search
- [New command: Filter by tags in current note](https://github.com/johansan/notebook-navigator/issues/298)

Tags
- [Rename tag](https://github.com/johansan/notebook-navigator/issues/245)
- [Delete tag / Rename tag](https://github.com/johansan/notebook-navigator/issues/131)
- [Click on tag in editor window to reveal tag in Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/177)
- [List pane: Filtering the files/notes in list pane by tags resp. tag tree populated by the tags inside the notes of the list](https://github.com/johansan/notebook-navigator/issues/313)
- [Re-use the code from Tags Overview plugin](https://github.com/johansan/notebook-navigator/issues/311)

UX
- [Support vertical splitting of file and folder panes](https://github.com/johansan/notebook-navigator/issues/227)
- [Option to Flip Dual Panel Layout (Folder Pane on the Right)](https://github.com/johansan/notebook-navigator/issues/85)
- [Make wikilinks in preview text clickable](https://github.com/johansan/notebook-navigator/issues/130)
- [Make text font size themable](https://github.com/johansan/notebook-navigator/issues/230)
- [Show Page Preview on hover](https://github.com/johansan/notebook-navigator/issues/232)
- [Auto hide list pane when clicking in main view](https://github.com/johansan/notebook-navigator/issues/246)
- [Import custom SVG icons](https://github.com/johansan/notebook-navigator/issues/261)

Settings
- [Tabbed or folded settings sections to ease navigation](https://github.com/johansan/notebook-navigator/issues/319)

Keyboard
-[Vim keybindings for navigation/file manipulation](https://github.com/johansan/notebook-navigator/issues/250)

Third party plugin integration
- [Add hooks in navtree for third party plugins (Hold CMD key on any file in the navigator for preview or open a float editor by using Hover Editor plugin)](https://github.com/johansan/notebook-navigator/issues/173)
- [Compatibility with supercharged links plugin](https://github.com/johansan/notebook-navigator/issues/91)

### THINGS TO KEEP AN EYE OUT FOR

[Enabling Cards workspace in theme AnuPpucin can cause artifacts to the Obsidian window border when NN plugin is loaded and Obsidian use transparency](https://github.com/johansan/notebook-navigator/issues/210)

### FIXED (here you can see what I did recently)

Startup
- [Custom startup folder and “home screen” document when starting up](https://github.com/johansan/notebook-navigator/issues/92)

Navigation pane
- [CANVA and BASE files as folder notes](https://github.com/johansan/notebook-navigator/issues/185)

Web page
- [Move documentation from GITHUB to notebooknavigator.com web site](https://github.com/johansan/notebook-navigator/issues/189)

List pane
- [CMD/CTRL Click to open in new tab](https://github.com/johansan/notebook-navigator/issues/101)

