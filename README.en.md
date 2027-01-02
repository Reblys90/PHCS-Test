<img src="icon.png" width="96" align="right" alt="Char Organizer">

# Char Organizer

[Deutsch](README.md) | **English**

A Dalamud plugin for FINAL FANTASY XIV that keeps your characters tidy: manage hotbars, macros, HUD and gear sets, sync them between characters and back them up.

> **Use at your own risk.** The plugin changes hotbars, macros and the HUD layout. Back everything up first ("Backup" tab). Third-party tools are against the FFXIV User Agreement.

## Installation

1. Press **Esc** in game to open the system menu and choose **Dalamud Settings** (or type `/xlsettings`). Go to the **Experimental** tab.
2. Under **Custom Plugin Repositories**, enter this address, add it with **+** and save:
   ```
   https://raw.githubusercontent.com/Reblys90/PluginControl/main/repo.json
   ```
3. Choose **Dalamud Plugins** in the system menu (or type `/xlplugins`), search for **Char Organizer** and install it.

> **One address for everything:** this address shows [all plugins by Reblys](https://github.com/Reblys90/PluginControl/blob/main/README.en.md#all-plugins-by-reblys) in the installer, new ones too. Each can be installed on its own. With [Plugin Control](https://github.com/Reblys90/PluginControl) you can manage them all in one place, they appear there automatically.

**Open:** in the plugin installer under "Installed Plugins", click the open button at Char Organizer, or type `/charorg`.

With [Plugin Control](https://github.com/Reblys90/PluginControl) you can also use all of Char Organizer in its tab, without a separate window.

**Update:** click "Update plugins" in the plugin installer.

There is also a short guide in game: **?** in the title bar or "Settings" → "Open guide".

The interface is German on a German game client and English on all others.

## First steps

1. **Back up:** "Backup" → "Chars", choose "Save as ...", click "All" and save.
2. **Let it learn names:** log in once with each character, so the plugin shows names instead of folder numbers.
3. **Pick a source:** under "Chars", set the character to copy from by default.

## Features

| Tab | What it does |
|---|---|
| **Sync** | Copy hotbars, macros, keybinds and HUD from a character, template or backup to other characters: everything, a selection, or only certain jobs and roles. Keybinds only for characters that are not logged in |
| **Chars** | Known characters and the default source |
| **HUD** | Show and hide hotbars, move, align and reshape hotbars and HUD elements with the mouse, save layout points |
| **Macros** | Create bar, craft and class macros, sort and edit macros. Bar macros can apply to all characters or just one, the source class is set per character and asked for after a sync |
| **Sets** | Sort gear sets and drag them between groups (**Sets** → **Groups** → **Manage groups**) |
| **Backup** | Back up characters, restore them and load them on another PC, save installed Dalamud plugins and bring them back |

Hide the tabs you don't need under "Settings". The global size is there too, and every page can have its own.

The example pictures show the German interface, the English one has the same layout. Details may differ from the current version.

### Sync

<a href="bilder/sync.png"><img src="bilder/sync.png" width="380" alt="Sync, single selection"></a><br>
<sub>Example picture, click to enlarge</sub>

1. Source: a character, a template or a backup
2. Target: the character that receives everything
3. Choose what is copied
4. Preview: what will be replaced on the target
5. Start copying

### Craft macros

<a href="bilder/craft-makros.png"><img src="bilder/craft-makros.png" width="240" alt="Editing a craft macro"></a><br>
<sub>Example picture, click to enlarge</sub>

1. Paste a rotation or delete the whole code
2. View: all in one or by parts
3. Remove a single part
4. Finished macros with line count, click the icon to change it
5. Place them on a hotbar right away if you like
6. Copy the rotation for Teamcraft
7. Create the macros in game

- Paste a rotation from the clipboard, for example from Teamcraft. Names from other game languages are translated.
- "Check and clean up" removes headings, blank lines and stray text. You are asked about lines that don't fit.
- Long rotations are split into several macros of up to 15 lines. A preview shows what will be created.
- Each macro can have its own icon: abilities, items, crafters' and gatherers' scrips and more.

The result is a set of normal game macros. They work without the plugin, and you press each part yourself.

### Sorting macros

<a href="bilder/makros-sortieren.png"><img src="bilder/makros-sortieren.png" width="380" alt="Sorting macros"></a><br>
<sub>Example picture, click to enlarge</sub>

1. What happens when the target slot is already in use
2. Take macros from the source
3. Move macros with the mouse, right-click changes the icon
4. Edit the selected macro directly
5. Save or discard the change

### Editing hotbars

- **Ctrl + drag** moves, swaps or removes hotbar contents.
- **Dragging from the game**, for example from the macro or actions menu: the bar and target slot are outlined, even with the window closed. Can be turned off under "HUD" → "Options".
- **"Editing: on / off"** in the title bar decides whether the game's hotbar lock is respected.
- Hotbar changes are saved right away. **"Undo"** reverts up to 10 of them.

### Backup

Page "Chars": tick characters, choose what to back up and where to, then click the green button.

- **in the plugin:** stays on this PC, for restoring quickly
- **Save as ...:** a ZIP wherever you like, for example for another PC

Under "Restore" on the same page you load either of them again. "Manage backups ..." lists all backups in the plugin, including the automatic ones: tick several at once, save them as a ZIP or delete them.

### Saving plugins and bringing them back

For a new PC or a reinstall: "Backup" tab, page "Plugins". The list stays in the plugin or goes into a file with "Save as ...", optionally also into the ZIP with the characters. Load it on the new PC under "Restore", tick what is missing and install it all at once. Missing addresses are added after you confirm. Only confirm addresses you trust. "Check if still available" shows for each plugin whether it is still offered for the current Dalamud version. In the file you can tick "Settings" for each plugin, the file then becomes a ZIP. They are read once and only written to your file. When you bring a plugin back, they are in place before it starts for the first time. On another PC you may have to choose folder paths in them again. If a plugin offers collected data, it is backed up too and added when you restore, without replacing what is there. Addresses and settings can contain personal access data, so don't share the file.

### Settings

- **Size:** global for all pages. At the top of each page you can choose its own size, which takes priority.
- **Visible tabs:** show or hide tabs and sub-tabs.
- **Switch in the server info bar:** "CO: on/off" next to clock and world toggles editing without opening the window.
- **Ask at login:** tells you when a character differs from the source.
- **Copy automatically at logout:** copies without asking when you log out the source character.

## All plugins by Reblys

**[See the list of all plugins](https://github.com/Reblys90/PluginControl/blob/main/README.en.md#all-plugins-by-reblys)**, it is updated automatically.

## News

<!-- neu:start (generated from CHANGELOG.md) -->

**Latest changes** (2026-12-30)
- **New:** Bar macros apply to all characters or only one, chosen per macro, after a sync you are asked which class the character takes its bars from, back up collected data of other plugins and add it again, if the plugin offers it, in the "Backup" tab, save the list of installed Dalamud plugins and reinstall it with all addresses and, if you like, settings at one click on a new PC, with a check whether they are still available, show and hide hotbars in the plugin, also by right-click, fully usable in the Plugin Control tab, drag gear sets into another group and reorder groups, target slot is outlined when dragging from the macro or actions menu, short in-game guide
- **Improvements:** Backing up and restoring characters and plugins on one page each, in the plugin or as a file, hotbar changes are saved right away and can be reverted with "Undo", show macros now display the bar for 5 seconds by default, clearer gear set list and interface, adjustable size per page and window, "Set menus" tab removed (macros already created stay)
- **Hotfix:** Single plugins can now really be ticked when bringing them back, outline when dragging from game windows now actually appears, fixed cut-off buttons and misaligned labels

<!-- neu:ende -->

## Bug or idea?

Please open an [issue](https://github.com/Reblys90/CharOrganizer/issues), ideally with the version number and a screenshot.

---

Not an official SQUARE ENIX product. FINAL FANTASY XIV © SQUARE ENIX
