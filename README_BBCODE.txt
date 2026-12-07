[SIZE="5"][COLOR="SeaGreen"]APH Search[/COLOR][/SIZE]
[COLOR="Gray"][i]Search settings, keybinds, add-ons, items, skills, champion stars, the map, quests, achievements, menus and slash commands, and jump straight to what you picked. When it's a place, it offers the closest way to travel there.[/i][/COLOR]

[SIZE="3"][COLOR="DarkOrchid"]Dependencies:[/COLOR][/SIZE]

This addon requires:
[LIST]
[*] [url="https://www.esoui.com/downloads/info4917-LibAPH.html"][COLOR="#FF69B4"]LibAPH[/COLOR][/url] [COLOR="Gray"][i](Required Unified helpers shared with my addons)[/i][/COLOR]
[/LIST]

Optionals for additional features:
[LIST]
[*] [url="https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html"][COLOR="#FF69B4"]LibAddonMenu-2.0[/COLOR][/url] [COLOR="Gray"][i](Required for the PC Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info584-LibHarvensAddonSettings.html"][COLOR="#FF69B4"]LibHarvensAddonSettings[/COLOR][/url] [COLOR="Gray"][i](Required for the Console Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info731-InventoryInsight.html"][COLOR="#FF69B4"]Inventory Insight[/COLOR][/url] [COLOR="Gray"][i](Account Items scope that searches your whole account)[/i][/COLOR]
[/LIST]

[b]Without the optional Dependencies:[/b] You can still run the addon entirely independent, and control its settings via built-in slash commands as a standalone utility. Without Inventory Insight the Account Items scope simply does not appear.

[SIZE="3"][COLOR="DarkOrchid"]Demos[/COLOR][/SIZE]

[b]PC[/b]
[SPOILER]
[b]Settings[/b]
[IMG]https://i.postimg.cc/g26Qb4sJ/APH-SEARCH-SETTINGS.gif[/IMG]

[b]Search bar position[/b]
[IMG]https://i.postimg.cc/6qmjDGG7/APH-SEARCHBAR-POSITION.gif[/IMG]

[b]Deleting search history[/b]
[IMG]https://i.postimg.cc/ZKqz2rX3/APH-SEARCH-DELETE-HISTORY.gif[/IMG]

[b]Search Add-ons & Game Settings[/b]
[IMG]https://i.postimg.cc/hP4KgFQt/APH-SEARCH-ADDON-SETTINGS-SEARCH.gif[/IMG]

[b]Achievement search[/b]
[IMG]https://i.postimg.cc/tJkyPkff/APH-SEARCH-ACHIEVEMENT-SEARCH.gif[/IMG]

[b]Collectible search and use[/b]
[IMG]https://i.postimg.cc/rw3TSKnV/APH-SEARCH-COLLECTIBLE-SEARCH-USE.gif[/IMG]

[b]Champion Point search[/b]
[IMG]https://i.postimg.cc/vBddNCdd/APH-SEARCH-CP-SEARCH.gif[/IMG]

[b]Crown Store search[/b]
[IMG]https://i.postimg.cc/d35PD1ZD/APH-SEARCH-CROWNSTORE-SEARCH.gif[/IMG]

[b]Feedback and report search[/b]
[IMG]https://i.postimg.cc/BnL9QJSS/APH-SEARCH-FEEDBACK-REPORT-SEARCH.gif[/IMG]

[b]Item set search[/b]
[IMG]https://i.postimg.cc/764pV7Sp/APH-SEARCH-ITEM-SET-SEARCH.gif[/IMG]

[b]Map search[/b]
[IMG]https://i.postimg.cc/B6CRw6g7/APH-SEARCH-MAPSEARCH.gif[/IMG]

[b]Outfit style search[/b]
[IMG]https://i.postimg.cc/G3qZF4tq/APH-SEARCH-OUTFIT-STYLE-SEARCH.gif[/IMG]

[b]Quest search with location suggestion[/b]
[IMG]https://i.postimg.cc/HsnFBT75/APH-SEARCH-QUESTSEARCH-LOCATIONSUGGESTION.gif[/IMG]

[b]Skill search[/b]
[IMG]https://i.postimg.cc/63BmRKXw/APH-SEARCH-SKILL-SEARCH.gif[/IMG]

[b]And many more...[/b]
[IMG]https://i.postimg.cc/KzQsDWGn/APH-SEARCH-TOME-WEEKLY-SEARCH.gif[/IMG]
[/SPOILER]

[b]Console[/b]
[SPOILER]
[b]Dungeon and quest search[/b]
[IMG]https://i.postimg.cc/fbT1VXhh/APH-SEARCH-CONSOLE-DUNGEON-SEARCH-QUEST-SEARCH.gif[/IMG]

[b]Feedback and report search[/b]
[IMG]https://i.postimg.cc/MpwC8NP6/APH-SEARCH-CONSOLE-DUNGEON-SEARCH-QUEST-SEARCH-X2.gif[/IMG]

[b]Map search[/b]
[IMG]https://i.postimg.cc/d1gfNxkp/APH-SEARCH-CONSOLE-MAP-SEARCH.gif[/IMG]
[/SPOILER]

[SIZE="3"][COLOR="DarkOrchid"]Controls[/COLOR][/SIZE]

Open the search bar with [color=#00FFFF]/fs[/color] or its keybind, Alt+S by default, then start typing. With a controller, on console or PC, hold the left trigger for a second instead [COLOR="Gray"][i](L2 on PlayStation, LT on Xbox)[/i][/COLOR], out of combat with no menu open. The add-on's settings can turn this off. Results appear as you type, ranked with the closest match on top.
[LIST]
[*] [b]Enter:[/b] open or jump to the highlighted result.
[*] [b]Up / Down:[/b] move through the results. On an empty box, Down opens your recent searches and Up steps back through them.
[*] [b]Shift+Tab:[/b] cycle the scope, the area you are searching.
[*] [b]Tab:[/b] accept the greyed-out completion shown at the end of the box.
[*] [b]Escape:[/b] close the bar.
[/LIST]

When a search finds nothing, a short hint under the box points at the next thing to try.

With a controller, [b]Y[/b] in the search box opens [b]Options[/b], with recent searches [COLOR="Gray"][i](while the box is empty)[/i][/COLOR] and the choices the keyboard bar's scope menu has: Fuzzy matching, Active scope and a tick for every scope. A tick flips in place, Map and the other groups open their own list, and B goes back to what you typed. The triggers jump 10 rows at a time, and holding the D-pad keeps moving either way.

[SIZE="3"][COLOR="DarkOrchid"]Search operators[/COLOR][/SIZE]

Advanced search understands a few operators you can mix:
[LIST]
[*] [color=#00FFFF]in:scope[/color] limits the search to one area, like [color=#00FFFF]in:quests[/color] or [color=#00FFFF]in:items[/color].
[*] [color=#00FFFF]in:scope:filter[/color] narrows further, and [color=#00FFFF]in:scope:name[/color], [color=#00FFFF]:desc[/color] or [color=#00FFFF]:category[/color] looks at only that part, like [color=#00FFFF]in:achievements:craglorn[/color].
[*] [color=#00FFFF]in:@Name[/color] opens a player's primary residence.
[*] [color=#00FFFF]"a phrase"[/color] keeps words together, [color=#00FFFF]-word[/color] leaves a word out, and [color=#00FFFF]a OR b[/color] matches either.
[*] [color=#00FFFF]~word[/color] matches close spellings for that one search, like [color=#00FFFF]~frend[/color]. [color=#00FFFF]?word[/color] matches by sound, like [color=#00FFFF]?stiven[/color] for Stephen.
[/LIST]

A persistent fuzzy mode, loose matching, can be turned on in the settings or the bar's menu; the operators above always override it.

[SIZE="3"][COLOR="DarkOrchid"]What it finds[/COLOR][/SIZE]
[LIST]
[*] Settings, keybinds, add-ons and their setting panels, menus and slash commands.
[*] Type a slash and an add-on's name, short name or global to list that add-on's commands, such as /aph, /clean, /alc or /autolua. Other authors' add-ons work by their folder name, title or initials, even when a command's own name shares nothing with its add-on, and each result names the add-on it belongs to. A command from an add-on that loads before APH-Search is matched by its name instead.
[*] Items in your bags, bank and craft bag, and item sets.
[*] Account-wide items through Inventory Insight, listed under Dependencies; the search hands your query to its window.
[*] Skills, the Champion tree, collectibles, outfit styles, allies, titles and emotes.
[*] Quests, achievements, the Lore Library, Tamriel Tomes and Tales of Tribute.
[*] The map, wayshrines, zones, dungeons, arenas, trials, houses and guilds.
[*] The Crown Store, in-game help, and the feedback and report screens.
[/LIST]

[SIZE="3"][COLOR="DarkOrchid"]How it works[/COLOR][/SIZE]

Thirty seconds after you log in, the add-on starts building a small in-memory index of each area you have on, a little per frame so the game does not stutter. It pauses during combat, and opening search first starts it right then. On console it is skipped when add-on memory runs high, and cleared once you finish searching. Nothing is written to disk; the index is rebuilt when needed.

On console, picking a Champion star picks Champion in the main menu, an alert names the button, and the add-on goes to the star once you open it. After Champion has opened once this session, picking a star opens it for you while add-on memory has room.

The Champion screen can push add-on memory past the console limit, so on console the direct open waits for room and the Champion Point scope starts off; turn it on in the settings. With a controller, the camera centers on the picked star once the constellation finishes zooming in.

Settings that change what a result does:
[list]
[*] [b]Jumps to players and friends' houses[/b] turns off travel to players and residence visits.
[*] [b]Blink what you picked[/b] turns off the blink on what a result opens.
[*] [b]Jump to menu entries[/b] and [b]Jump to map spots[/b] [COLOR="Gray"][i](both on by default)[/i][/COLOR] move you to the skill, Champion star, achievement or setting, or to the wayshrine, quest or other spot on the map. With them off, the menu opens at the top, the map opens where it was, and APH-Search says where the result is.
[*] Travel to players and friends works either way.
[/list]

Matching runs in passes and keeps the closest result on top: exact and start-of-word matches first, then typo-tolerant matches, then three-letter chunk matches called trigrams, then sound-alike and loose matches. In a multi-word search, rarer words count for more. Your recent searches are kept with how often you use each one, newest first, and are stored so they survive a change of game language. When the list is full, the least-used and oldest search goes first, and the five newest always stay.

Picking a place on the map draws a mark around it. [b]Map mark[/b] picks a circle, a rounded shape or just the waypoint, [b]Map mark color[/b] picks one of 9 colors, Random, or Rainbow, which keeps moving through the colors, and [b]Animate the map mark[/b] makes it pulse. These sit in the PC settings. Console uses the default, a pulsing circle in a random color. Each mark also sets a waypoint that shows on the compass.

[SIZE="3"][COLOR="DarkOrchid"]Slash Commands[/COLOR][/SIZE]

[LIST]
[*] [color=#00FFFF]/fs[/color]: opens the search bar.
[/LIST]

[center]
[b][COLOR="Orange"]⚠️ CONSOLE TESTING NOTES ⚠️[/COLOR][/b]
This addon was developed and tested on [b][COLOR="#FF69B4"]PC / Steam Deck[/COLOR][/b] [COLOR="Gray"][i](using Force Console Flow for console testing)[/i][/COLOR].

[SIZE="5"][COLOR="Red"]LICENSE & USAGE[/COLOR][/SIZE]

Copyright © 2026 [COLOR="#FF69B4"]@APHONlC[/COLOR]. All rights reserved. See LICENSE.md

[COLOR="Gray"][i](For permissions or inquiries, contact [COLOR="#FF69B4"]@APHONlC[/COLOR] on ESOUI.)[/i][/COLOR]

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://github.com/Flat-Badger-1971/eso-api"][color=#fa9c1b]@Flat-Badger-1971[/color][/url]
[url="https://www.esoui.com/downloads/info7.html"][color=#fa9c1b]@sirinsidiator & @Seerah[/color][/url][COLOR="Gray"][i](LibAddonMenu-2.0)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info584.html"][color=#fa9c1b]@Harven & @votan[/color][/url][COLOR="Gray"][i](LibHarvensAddonSettings)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info1624.html"][color=#fa9c1b]@SinusPi, @merlight, @Rhyono, @Dolgubon[/color][/url][COLOR="Gray"][i](Zgoo High Isle)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2601.html"][color=#fa9c1b]@Baertram[/color][/url][COLOR="Gray"][i](Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")[/i][/COLOR]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@Drakius192[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]