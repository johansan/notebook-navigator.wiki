Welcome to the Notebook Navigator roadmap!

### Features that will not be added

- I will not make NN look like the built-in explorer **mixing folders and files in the same pane**. If you have certain files that you must see in your navigation pane you can pin them to the Shortcuts section on top. 
- I also will not implement features that hack into the Obsidian editor using **monkey-patching** or **DOM-hacks**.
- **Excalidraw previews** - if you want Excalidraw-previews I recommend you contact the plugin author and ask him to save the document as PNG images in your Obsidian resources folder, and then saves that filename as property. Should be easy for him, and would make it very easy to add Excalidraw previews to NN. Before that adding support for Excalidraw previews is not technically possible in a way that fits into the NN architecture.

<br/>

### OBSIDIAN INTEGRATION - Will not implement

- [Show NN tag colors in tags showing in Obsidian editor](https://github.com/johansan/notebook-navigator/issues/287)
- [Keep tags shown in the editor the same color as tags in Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/280)
- [Hook into Obsidian breadcrumbs - Change so links open with Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/277)
- [Click on Obsidian breadcrumbs to take you to Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/306)

<br/>

### USER FEATURE REQUESTS (IN NO SPECIAL ORDER)

API Integrations with other plugins
- [Expose API functions to allow integration with folder items sorting providers (e.g. Custom File Explorer sorting plugin)](https://github.com/johansan/notebook-navigator/issues/286)
- [Add Excalidraw Featured Image Support](https://github.com/johansan/notebook-navigator/issues/384)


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

Folders
- [Add omnisearch/filter functionality to folder / tag navigation pane](https://github.com/johansan/notebook-navigator/issues/293)
- [Add visual separators between folder](https://github.com/johansan/notebook-navigator/issues/302)
- [Provide a way to have dividers in the navigation pane to visually separate groups of folders](https://github.com/johansan/notebook-navigator/issues/361)


Folder notes
- [Convert note into folder with foldernote](https://github.com/johansan/notebook-navigator/issues/237)
- [Make folder notes templatable](https://github.com/johansan/notebook-navigator/issues/343)
- [Make folder notes show in subfolders even when show descendants is off](https://github.com/johansan/notebook-navigator/issues/288)
- [Support folder notes in parent folder](https://github.com/johansan/notebook-navigator/issues/387)

List pane
- [Manual file sorting](https://github.com/johansan/notebook-navigator/issues/197)
- [Prevent an already open file from being opened in new tab](https://github.com/johansan/notebook-navigator/issues/143)
- [Display file size in the list pane](https://github.com/johansan/notebook-navigator/issues/235)
- [Keyboard navigation - open notes with ENTER](https://github.com/johansan/notebook-navigator/issues/233)
- [Ignore first line of note text in text preview](https://github.com/johansan/notebook-navigator/issues/249)
- [Customize height of file preview cards](https://github.com/johansan/notebook-navigator/issues/262)
- [Add global setting to default all file views in SLIM appearance](https://github.com/johansan/notebook-navigator/issues/289)
- [Render image previews from image URLs in properties](https://github.com/johansan/notebook-navigator/issues/322)
- [Allow Manual Sort in Subfolders / Favorites / Notes](https://github.com/johansan/notebook-navigator/issues/328)
- [Auto-icons for certain notes](https://github.com/johansan/notebook-navigator/issues/331)

Notes
- [Omit HTML tags in text previews](https://github.com/johansan/notebook-navigator/issues/251)

Search
- [New command: Filter by tags in current note](https://github.com/johansan/notebook-navigator/issues/298)
- [Better tag filtering in list pane (like in Bear app)](https://github.com/johansan/notebook-navigator/issues/341)
- ["Search for file" to send a note to obsidian search plugin](https://github.com/johansan/notebook-navigator/issues/342)

Tags
- [Rename tag](https://github.com/johansan/notebook-navigator/issues/245)
- [Delete tag / Rename tag](https://github.com/johansan/notebook-navigator/issues/131)
- [Click on tag in editor window to reveal tag in Notebook Navigator](https://github.com/johansan/notebook-navigator/issues/177)
- [List pane: Filtering the files/notes in list pane by tags resp. tag tree populated by the tags inside the notes of the list](https://github.com/johansan/notebook-navigator/issues/313)
- [Re-use the code from Tags Overview plugin](https://github.com/johansan/notebook-navigator/issues/311)
- [Create note inside a tag with "New note" button just like inside a folder](https://github.com/johansan/notebook-navigator/issues/344)
- [Allow tag selection to filter the current folder view](https://github.com/johansan/notebook-navigator/issues/364)

UX - Look and feel
- [Support vertical splitting of file and folder panes](https://github.com/johansan/notebook-navigator/issues/227)
- [Option to Flip Dual Panel Layout (Folder Pane on the Right)](https://github.com/johansan/notebook-navigator/issues/85)
- [Make wikilinks in preview text clickable](https://github.com/johansan/notebook-navigator/issues/130)
- [Make text font size themable](https://github.com/johansan/notebook-navigator/issues/230)
- [Show Page Preview on hover](https://github.com/johansan/notebook-navigator/issues/232)
- [Auto hide list pane when clicking in main view](https://github.com/johansan/notebook-navigator/issues/246)
- [Import custom SVG icons](https://github.com/johansan/notebook-navigator/issues/261)
- [Make navpane and filelist have same background color on desktop in single pane mode](https://github.com/johansan/notebook-navigator/issues/312)
- [Have a optional section with 'open notes'](https://github.com/johansan/notebook-navigator/issues/381)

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

Shortcuts
- [Pin folder top of navigation pane](https://github.com/johansan/notebook-navigator/issues/228#issuecomment-3312921376)
- [Add extra context for folders that can be rearranged hierarchically by dragging](https://github.com/johansan/notebook-navigator/issues/128)

Startup
- [Custom startup folder and “home screen” document when starting up](https://github.com/johansan/notebook-navigator/issues/92)

Navigation pane
- [CANVA and BASE files as folder notes](https://github.com/johansan/notebook-navigator/issues/185)

Web page
- [Move documentation from GITHUB to notebooknavigator.com web site](https://github.com/johansan/notebook-navigator/issues/189)

List pane
- [CMD/CTRL Click to open in new tab](https://github.com/johansan/notebook-navigator/issues/101)

