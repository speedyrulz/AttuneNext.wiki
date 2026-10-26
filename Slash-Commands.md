# Slash Commands

`/an` and `/attunenext` are interchangeable. Arguments aren't case-sensitive. Anything unrecognised just toggles the window.

## Everyday

| Command | What it does |
|---|---|
| `/an` | Open / close the main window |
| `/an help` | List the commands in chat |
| `/an browse` (or `/anbrowse`) | Open / close the [Simple Browse Window](Simple-Browse-Window). In a macro: `/run AttuneNextBrowse()` |
| `/an settings` (or `config`, `options`) | Open the Interface Options panel |
| `/an minimap` | Show / hide the minimap button |
| `/an hud` | Turn the [instance HUD](In-Game-Helpers#instance-hud) on / off |
| `/an unskinned` (or `classic`, `skin`) | Toggle the plain, unskinned layout |
| `/an scale <0.5–2.0>` | Resize the main window, e.g. `/an scale 1.25` |

## Recommendations and run times

| Command | What it does |
|---|---|
| `/an timemode <off\|builtin\|personal\|both>` | Set how [run length](Run-Length-and-Speed-Buff) weighs into recommendations. With no argument, prints the current mode. |
| `/an times` (or `/an challenge`) | List known personal clear times (from your Speed Buff) |
| `/an times reset` (or `/an challenge reset`) | Clear recorded Speed Buff / Dungeon Challenge data |

## Nameplates

| Command | What it does |
|---|---|
| `/an plates` | Cycle [nameplate marking](In-Game-Helpers#nameplate-marking): Off → On → Respect filters |
| `/an plates report` | Summary of the nameplate index for the current zone |
| `/an plates why` | Explain why the target / mouseover NPC is or isn't marked |

## Data, performance and troubleshooting

| Command | What it does |
|---|---|
| `/an src <itemId>` | Print every source of an item with its source type, object type/id, drop chance, object name and zone. Handy for [reporting data issues](FAQ-and-Troubleshooting#reporting-a-data-problem). |
| `/an reset` | Full rescan: clears every cache, including the saved scan, and rebuilds. Same as the ⟳ button. |
| `/an perf` | Lua memory, background jobs, whether caches are warm, and cache sizes, before and after a garbage collection |
| `/an flush` | Release the item-source cache and report how much memory it freed |
| `/an debug` | Toggle verbose debug logging (also shows quest ids on quest rows) |
| `/an ldb [dump\|globals]` | Developer diagnostic: dumps the Leaderboards menu's frame text and related globals |
