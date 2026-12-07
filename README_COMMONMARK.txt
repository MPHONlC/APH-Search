# APH Search

*Search settings, keybinds, add-ons, items, skills, champion stars, the map, quests, achievements, menus and slash commands, and jump straight to what you picked. When it's a place, it offers the closest way to travel there.*

## Dependencies

Requires **LibAPH** (shared helper library, hard dependency).

Optionals for additional features:
- **LibAddonMenu-2.0:** required for the PC Settings Menu.
- **LibHarvensAddonSettings:** required for the Console Settings Menu.
- **Inventory Insight (IIfA):** adds Account Items scope that searches your whole account and opens Inventory Insight's window on the result.

Without the optional dependencies, the addon still runs entirely independently and can be controlled via built-in slash commands as a standalone utility. Without Inventory Insight the Account Items scope simply does not appear.

## Controls

Open the search bar with `/fs` or its keybind (Alt+S by default), then start typing. With a controller, on console or PC, hold the left trigger for a second instead (L2 on PlayStation, LT on Xbox), out of combat with no menu open. The add-on's settings can turn this off. Results appear as you type, ranked with the closest match on top.

- **Enter:** open or jump to the highlighted result.
- **Up / Down:** move through the results. On an empty box, Down opens your recent searches and Up steps back through them.
- **Shift+Tab:** cycle the scope, the area you are searching.
- **Tab:** accept the greyed-out completion shown at the end of the box.
- **Escape:** close the bar.

When a search finds nothing, a short hint under the box points at the next thing to try.

With a controller, **Y** in the search box opens **Options**, with recent searches (while the box is empty) and the choices the keyboard bar's scope menu has: Fuzzy matching, Active scope and a tick for every scope. A tick flips in place, Map and the other groups open their own list, and B goes back to what you typed. The triggers jump 10 rows at a time, and holding the D-pad keeps moving either way.

## Search operators

Advanced search understands a few operators you can mix:

- `in:scope` limits the search to one area, like `in:quests` or `in:items`.
- `in:scope:filter` narrows further, and `in:scope:name`, `:desc` or `:category` looks at only that part, like `in:achievements:craglorn` or `in:items:desc`.
- `in:@Name` opens a player's primary residence.
- `"a phrase"` keeps words together, `-word` leaves a word out, and `a OR b` matches either.
- `~word` matches close spellings for that one search, like `~frend`. `?word` matches by sound, like `?stiven` for Stephen.

A persistent fuzzy mode (loose matching) can be turned on in the settings or the bar's menu; the operators above always override it.

## What it finds

- Settings, keybinds, add-ons and their setting panels, menus and slash commands.
- Type a slash and an add-on's name, short name or global to list that add-on's commands, such as /aph, /clean, /alc or /autolua. Other authors' add-ons work by their folder name, title or initials, even when a command's own name shares nothing with its add-on, and each result names the add-on it belongs to. A command from an add-on that loads before APH-Search is matched by its name instead.
- Items in your bags, bank and craft bag, and item sets.
- Account-wide items through Inventory Insight (see Dependencies); the search hands your query to its window.
- Skills, the Champion tree, collectibles, outfit styles, allies, titles and emotes.
- Quests, achievements, the Lore Library, Tamriel Tomes and Tales of Tribute.
- The map, wayshrines, zones, dungeons, arenas, trials, houses and guilds.
- The Crown Store, in-game help, and the feedback and report screens.

## How it works

Thirty seconds after you log in, the add-on starts building a small in-memory index of each area you have on, a little per frame so the game does not stutter. It pauses during combat, and opening search first starts it right then. On console it is skipped when add-on memory runs high, and cleared once you finish searching. Nothing is written to disk; the index is rebuilt when needed.

Matching runs in passes and keeps the closest result on top: exact and start-of-word matches first, then typo-tolerant matches, then three-letter chunk (trigram) matches, then sound-alike and loose matches. In a multi-word search, rarer words count for more. Your recent searches are kept with how often you use each one, newest first, and are stored so they survive a change of game language. When the list is full, the least-used and oldest search goes first, and the five newest always stay.

On console, picking a Champion star picks Champion in the main menu for you to open with A. Champion Point search isn't friendly to console memory, so the add-on opens Champion on the star by itself only once it has opened this session and while add-on memory has room. The scope starts off on console; turn it on in the settings.

Settings that change what a result does:

- **Jumps to players and friends' houses** turns off travel to players and residence visits.
- **Blink what you picked** turns off the blink on what a result opens.
- **Jump to menu entries** and **Jump to map spots** (both on by default) move you to the skill, Champion star, achievement or setting, or to the wayshrine, quest or other spot on the map. With them off, the menu opens at the top, the map opens where it was, and APH-Search says where the result is.
- Travel to players and friends works either way.

Picking a place on the map draws a mark around it. **Map mark** picks a circle, a rounded shape or just the waypoint, **Map mark color** picks one of 9 colors, Random, or Rainbow, which keeps moving through the colors, and **Animate the map mark** makes it pulse. These sit in the PC settings. Console uses the default, a pulsing circle in a random color. Each mark also sets a waypoint that shows on the compass.

## Slash Commands

- `/fs`: opens the search bar.

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- ESOUI Wiki
- @sirinsidiator
- @Flat-Badger-1971
- @sirinsidiator & @Seerah (LibAddonMenu-2.0)
- @Harven & @votan (LibHarvensAddonSettings)
- @SinusPi, @merlight, @Rhyono, @Dolgubon (Zgoo High Isle)
- @Baertram (Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")

Testers & Suggestions:
- @Drakius192

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI
