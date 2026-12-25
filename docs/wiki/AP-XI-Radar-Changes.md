# AP XI Radar: Changes

[AP XI Radar](AP-XI-Radar)

## 0.1.10 (alpha, not released)

For XI Forever v0.5.0 and v0.5.7 (TantaSuite 0.1.8 was tried there in the game only briefly). With what came in 0.1.3 to 0.1.9. I tested it outside the game only. The monsters, places and names of v0.5.7 are the same as those of v0.5.0.

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

### Changed since 0.1.2, my last test build

- **Larger words on the Overlay.** They grow with your screen and are never smaller than on a 1080 screen. *Not tried in the game yet.*
- **Text size** was called Name text size and changed only the names. Now it changes all words of the Overlay, goes from 10 to 26, and stands among the first settings of the **Overlay** screen. *Not tried in the game yet.*

### Removed since 0.1.2

- **Zone maps**, with Whole zone, the map square such as (H-9), map packs and map pictures of your own. Earlier test versions had maps of whole zones. The numbers for them came with AP Radar 3 and the map.ini community edition, and I found no licence for them. So I took them out, and I am going to ask. If the answer is yes, zone maps come back. Your map choices stay in your settings until then.
- The built-in list of notorious monsters is 567 names shorter: it is made from XI Forever's own data alone now. Your own list is not touched, and you can add any name.
- Nine old entries of the placeholders. Most were no monsters at all.

### Fixed since 0.1.2

- Without a zone map the map could not be dragged and **Follow** did nothing. Alone, without TantaSuite, it could not be zoomed either. *Not tried in the game yet.*
- The Overlay covered open windows. Now it stays behind them. The alert line at the top of the screen still stands in front. *Not tried in the game yet.*
- The name of your target ran into its ring. *Not tried in the game yet.*
- On screens with more than 1080 lines the words of the Overlay were far too large in TantaSuite, at 4K twice as large as meant. *Not tried in the game yet.*
- Lines around the Overlay, such as an alert, reached far over the game beside a small radar. They get smaller now to fit its width, down to their size on a 1080 screen. *Not tried in the game yet.*
- The box of the badge "click-through" stuck out of a small radar. It stays inside now, with fewer words when there is no room. *Not tried in the game yet.*
- A long name with wide letters ran out of the info box. *Not tried in the game yet.*
- **Undo** brought back the timer of a monster that had come up again, when you had pressed clear a second time or switched Radar off and on in between. *Not tried in the game yet.*

### Everything it does, in this first release

**Map**
- The zone around you, with monsters, notorious monsters (NMs), NPCs, players, your party, doors, chests and ??? spots. It opens on you and goes with you.
- Drag and zoom, and **Follow**, which brings the map back to you.
- Point at a dot for its name, HP and distance. No name covers another; what finds no room stands behind "+N".
- Your own markers with a picture and a colour, numbered marks on monsters, and a flag that shows the way.
- A **Legend**, a trail of where you walked, range rings and rings around aggressive and linking monsters.
- **Map window**: the map in a window of its own.

**Hunt**
- One list with all monsters of a zone, NMs, what is up now, what you hunt, placeholders, times of death and respawn timers.
- Click a monster to hunt every one of it, or choose single spawn numbers. Hunting an NM shows its placeholders too.
- When a hunted monster or NM dies in your sight, its time of death is noted and the respawn is counted.

**NM list**
- The names Radar treats as notorious. Add your own, add your target, search, save, or go back to the built-in list.

**Overlay**
- A small round radar over the game, seen from above with you in the middle. In TantaSuite it is off until you switch it on.
- You choose its range, size, text size, opacity, place and colours, and more than thirty parts, such as names, levels, HP bars, a compass, timers or the clock.

**Alerts**
- A flash, a line on the screen, a sound and a chat line when something you watch for appears.

**The rest**
- A search over all settings, filters for monsters, NPCs and players, profiles, keys you can change, and the command `/xiradar help`.
- **Undo** brings back what a press threw away, for two minutes. It never puts old things over newer ones.
- The first time, it takes over hunts, alerts, marks, times of death and settings of an older XI Radar. The older files are not changed.
- A save that did not work is tried again every 30 seconds, and the tab says so.
- Levels, respawn times and placeholders are those of XI Forever v0.5.0. They are the same in v0.5.7.
- It follows the theme, the letter size and **Reduce motion** of TantaSuite. It also runs alone, without TantaSuite.
- It only looks. It never moves you, targets anything or attacks, and it sends nothing to the server.

I have used an earlier test build in my own game. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7. Radar has no server part, so there is nothing to try on a server.

### Known limits

- The Overlay is a flat map seen from above. A dot shows the direction and the distance, it does not stand on the monster. It turns with your character, not with the camera, so with the camera swung round the dots stand to one side.
- Beside a very small radar, about 200 pixels or less, a long line can still reach a little past its edge, and with nearly all extras on some lines lie over each other.
- Those of the first build below still count.

## 0.1.2

- **Map window**: the map in a window of its own.
- **Overlay** has a screen of its own with all its settings, and one switch on every screen.
- The add-on is called **AP XI Radar** now.

## 0.1.0-test10, TantaSuite edition (a test build, not released)

The first build of the add-on. Everything below was tested outside the game only, with stand-ins for Ashita and for the screen; it had not been played in the game then. The record is in `docs/TESTING.md` of the repository.

**Added**

- XI Radar as an Ashita add-on: the radar over the game, the zone map, the Hunt list, spawn alerts, camping timers and all the settings, without a second program.
- The same folder also runs as the Radar tab of TantaSuite. There, nothing is drawn over the game until you tick **Over the game**; Move mode shows its box when you ask for it.
- The map opens on you, about 150 yalms across, and remembers how far in you had it. Your position and the buttons **Follow**, **Near me** / **Whole zone**, **-** and **+** stand below the map.
- The zone's name is the title of the map.
- In TantaSuite, **Undo** for what a press throws away.
- What an older XI Radar kept is taken over once in TantaSuite. The older files stay unchanged. See [Coming from an older Radar](AP-XI-Radar-Coming-from-an-older-Radar).
- Every press in the tab is answered in one line.
- The licence (GPL-3.0) is in the add-on's folder, and the file `NOTICE` lists the credits.

**Changed, in TantaSuite**

- The Radar tab is made of the box's own parts and follows its theme, letter size and Reduce motion. A colour you set yourself wins. The radar over the game and the alert banners take the theme's colours and letter size too. With Reduce motion nothing blinks or breathes.
- One row of screens: Map, Hunt, NM list and Settings. Everything rare is behind **More**, and the map fills the window.
- The Hunt filters are one list together with placeholders, times of death and respawn timers.
- **Settings** has a search over all options, and its pages are Over the game, On the map, Alerts and camping, Hunt list, Keys, Profiles and Everything else.
- A game packet that another add-on has blocked is left alone. Alone, XI Radar still reads it.

**Fixed**

- A name you add to the NM list and save counts at once in the alerts, on the radar over the game and in the Hunt list. Before, it needed `/xiradar reload data` or a new start.
- **Use the built-in list** brings the built-in names back at once.
- When your settings or your NM list cannot be saved, XI Radar tries again every 30 seconds, whatever you changed, and says so. A list that could not be saved yet is in use at once, and the tab says so.
- A settings file that cannot be read is told in chat, instead of silently starting from the first values.
- On the map in the tab no name covers another name, a dot or your own arrow; what finds no room stands behind "+N". In the stand-alone Radar window the names of NMs, ??? spots and hunted monsters move to a free place when theirs is taken.
- Monsters with an apostrophe in their name are found, hunted and timed like any other, listed once.
- Monsters, objects and placeholders follow the server data of XI Forever v0.5.0; many respawn times and levels were wrong before. Dynamis shows no placeholders.
- The map pictures of the separate program are found when its folder stands beside "XI Forever Offline", wherever that is.
- In TantaSuite a missing map picture is told on the tab only, not in the chat.
- Removed: the lamps switch, which did nothing, and three switches that did nothing in the Display tab of the stand-alone add-on.
- `NOTICE` says correctly that the scale of the native game maps, and the floor areas of most of them, come from AP Radar too.

**Known limits**

- No map pictures are included.
- How it looks and what it costs in the game has not been checked.
- The names it uses from Ashita were looked up, outside the game, in the Ashita that XI Forever v0.5.0 installs, and for an earlier build also for v0.5.1 to v0.5.3. That shows the names exist, not that they behave. Nothing was started on any of those versions.
- The monster, NM and placeholder tables were generated from XI Forever's server data; the NM names are partly AP Radar 3's list too. Whether they fit a newer XI Forever version has not been checked.
