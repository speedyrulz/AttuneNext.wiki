# Performance and Caching

AttuneNext works on a database of tens of thousands of items, but it's built so that nothing heavy runs on the main thread while you play.

## What happens at login

1. **Instant numbers.** On logout the addon saves a snapshot of every item's status. At login it shows real numbers from that snapshot right away, refreshes in the background once the server's data arrives, and announces when it's current.
2. **The structural scan.** The first time ever (and after a rescan), AttuneNext walks the server's loot database to work out which items belong to which expansion, instance, difficulty, zone, vendor and profession. Lists show **Scanning…** for a second or two.
3. **The saved scan.** That scan is **saved between sessions**, so from your next login the window opens instantly. It's keyed to the **server data version and the addon version**, and a change to either triggers one automatic rebuild.
4. **Background warm-up.** After the scan, a warm-up pre-computes the per-item details your **active filters** need, so the first visit to a screen doesn't stall.

Your **attunement progress is always read live**, so the numbers are never stale. Only the structure is cached.

## The background pump

Expensive work (scans, run rankings, recommendation picks, the What's Left report) runs on a background pump that takes **about 10 ms per frame**. Screens paint immediately and fill in a moment later. That's why you'll occasionally see *Scanning…*, *Finding a pick…* or `...` placeholders.

## Filter-aware warm-up

The warm-up only computes what your current filters actually read. With default settings it skips bind types, accessory slots, quest-side data and item levels for the whole database, including thousands of hidden tooltip scans nothing was going to use. Switch one of those filters on and the missing data is topped up in the background instead of stalling the next screen.

## Caches and when they clear

- Stats and lists are cached until something actually changes: a filter, an attune **completing**, a zone change that matters, new vendor or profession data.
- Progress ticks from the server (which arrive on almost every kill while wearing attuning gear) don't wipe the caches. Only a finished attune does.
- Merchant, profession-window, currency and aura events check whether anything really changed before invalidating anything.
- Scrolling only repaints rows; it never rebuilds the list.

## Rescanning

Press **⟳ Rescan** in the top bar, **Rescan loot DB** in Interface Options, or type `/an reset`. This throws the saved scan away and rebuilds it. Do it:
- after a big server content patch, if lists look wrong;
- if a filter is hiding items the client hadn't cached yet (bind type, accessories), since a rescan re-checks them.

You usually don't need to: a new server data version or addon version rebuilds automatically.

## Memory

v3.6.0 roughly halved the addon's data memory. The bulk data files are stored in a packed form, and per-item flags share one compact table. See [Developer Notes](Developer-Notes).

| Command | Shows / does |
|---|---|
| `/an perf` | Lua memory (before and after a garbage collection), background jobs, whether caches are warm, cache sizes |
| `/an flush` | Releases the item-source working set and reports what was freed |

## Saved data size

To keep `AttuneNext.lua` in SavedVariables small:
- vendor prices and stock are stored only for **attunable** items;
- "unlimited stock" isn't written at all (it's the default);
- alt snapshots are one compact string per character and expire after 60 days unplayed;
- old-format saved data is cleaned up automatically, once.
