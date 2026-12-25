# AP XI Radar: Coming from an older Radar

[AP XI Radar](AP-XI-Radar)

![What came over from an older XI Radar, and what did not](media/radar-older.gif)

There are two older things called XI Radar. This page says how they relate to the add-on.

## Where are the zone maps?

If you know the older add-on or the separate program, you will miss them: the maps of whole zones, **Zone maps**, **Whole zone**, the map square such as (H-9), and the map packs. They are not in this version, and map pictures of your own cannot be shown.

Earlier test versions had maps of whole zones. The numbers for them came with AP Radar 3 and the map.ini community edition, and I found no licence for them. So I took them out, and I am going to ask. If the answer is yes, zone maps come back. I would rather ask late than not at all.

- Your map choices are not lost. In TantaSuite they stay in your settings, and those of an older Radar stay in its own files.
- The map around you, the hunt list, placeholders, times of death, timers, alerts, the Overlay, your markers and your flag are all there.
- The built-in list of notorious monsters is shorter for the same reason. Your own list is taken over as it is, and you can add any name.

## The separate program, XI Radar.exe

The program (`XI Radar.exe`, version 1.2.0 at the time of writing) is **another product**. It has its own windows, its own tray icon and its own updater, and it reads the game through a plugin. This add-on does none of that: it draws inside the game through Ashita, with no second program to start.

The add-on is built on the same ideas and the same data, and keeps the program's keys (Ctrl+Alt+M, Ctrl+Alt+H, Ctrl+Alt+O, and so on; see [Keys and commands](AP-XI-Radar-Keys-and-commands)), plus the plain key M. It does not change or replace the program, and it never writes in its folder.

**Use the program or Radar in TantaSuite, not both together.** Both would draw a radar over the game and both would bind the same keys. If the TantaSuite setup finds the program next to your game folder, it tells you so.

## An older XI Radar add-on

If you ran an earlier XI Radar add-on on its own (`XIRadar`), it kept its settings, its marks and times of death and its NM list in `config\addons\XIRadar` of Ashita.

## What is taken over

When you install with the TantaSuite setup, it looks for the older ones and says what it found. It then copies, for each character, what they kept into the TantaSuite settings folder, in a folder named `import`:

- from the older add-on: the NM list, the settings, and the file with marks and times of death;
- from the separate program: its settings (`config.json`), markers, spawn log, custom ranges, NM list and profiles.

The first time you load Radar, it takes over what it finds in those copies, for each character: hunts, alert rules, filters, markers and marked monsters, times of death, the spawn log, your NM list, keys, range rings, profiles, colours and settings. The older files stay unchanged: nothing is moved, rewritten or deleted, in either place. It happens once: later changes in the older one do not follow.

- What you have set here already stays. Lists are added to, without doubles. Where the older add-on and the program both had something, the add-on's is taken.
- The radar over the game stays off until you switch it on, and so do alerts for other players and repeated alerts. Folders, window places and the server feed are left out.
- A damaged file is named and left out; the rest comes. A file that cannot be read at that moment is tried again at the next start.
- The tab says once what came over and what did not fit. Later it is behind the three dots: **What came over from the older XI Radar**.

This happens only in TantaSuite. The alone add-on keeps using its own files.

## If the older add-on is also switched on

The older add-on and Radar in TantaSuite cannot work together (see [Troubleshooting](AP-XI-Radar-Troubleshooting)). The TantaSuite setup can switch the older add-on off for you; it shows what it does first, and Undo takes it back.
