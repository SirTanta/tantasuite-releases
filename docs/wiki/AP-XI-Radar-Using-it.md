# AP XI Radar: Using it

[AP XI Radar](AP-XI-Radar)

AP XI Radar has five screens: **Map**, **Hunt**, **NM list**, **Overlay** and **Settings**. The map can also stand in a window of its own, and the Overlay is a small radar drawn over the game. This page goes through them in that order. Words in bold are the ones on the screen.

The moving pictures are drawings by the add-on's own code, made outside the game. The map in them is an invented island, and people and places are made up.

## First: find one monster and walk to it

You need nothing but yourself. Stand in a field with monsters around.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **AP XI Radar**. No such tab? Open **+ Add-ons** and press **Load** beside AP XI Radar.
   *You see a map with you in the middle and a dot for each monster near you. If it says that a map picture is missing, that is fine: no pictures are included, and the dots show all the same.*
2. Press **Hunt**, and choose **Up now** in the box at the left.
   *A list of what stands near you. At the right of each name you read how far it is, for example "up, 24y". The y is for yalms.*
3. Click the monster you want.
   *Its row turns blue, and a line says "Hunting every ..." with its name.*
4. Press **Map**.
   *The monster has a larger dot in a colour of its own, and its distance stands beside its name.*
5. Walk that way.
   *The map goes with you, and the number beside the name gets smaller until you stand in front of it.*

That was it. Radar only looks. It does not walk, target or attack for you.

![Choose a monster under Up now, then walk to it by the map](media/radar-first-time.gif)

*A drawing with made-up people and places, not a picture from the game.*

**To stop it:** press **Hunt** and click the same row again. To close Radar, open **+ Add-ons** and press **Unload** beside AP XI Radar.

## The AP XI Radar tab

In TantaSuite the tab has a title on top and, next to it, one row of buttons: **Map**, **Hunt**, **NM list**, **Overlay** and **Settings**. The one that is open is lit. Below them, on every screen, are two switches: **Map window** and **Overlay**. Both are off at first. At the right are a magnifying glass (**Zone maps**) on the Map screen, and three dots (**More**) on every screen. What More holds depends on the screen.

Every press is answered in one line for a few seconds: right below the title, and on the Map screen on the map itself. The tab follows the box's theme, letter size and Reduce motion, and can be popped out into a window of its own with the box's **Pop out**.

Alone, XI Radar has three windows of its own instead; see the end of this page.

## Map

![The map near you, closer, the whole zone, and back](media/radar-map.gif)

The zone's name is the title. The map opens on you, about 150 yalms across, and remembers how far in you had it. Monsters, NPCs, other players, doors and chests are drawn around you as dots and small signs; **More > Legend** says what each one means.

Below the map in the Radar tab, at the right, are four buttons (the stand-alone Radar window has a row of buttons instead, see the end of this page). While something can be had back, **Undo** joins them. In a narrow window they stand under the position line.

| Button | What it does |
|---|---|
| **Follow** / **Following** | The map goes with you, or stays where it is. It is **Following** while it goes with you. |
| **Near me** / **Whole zone** | Back to what is near you, or all of the zone. The button shows what it will do next. |
| **-** | See further |
| **+** | Closer |

The mouse wheel does the same as **+** and **-**. Drag the map to look around: after a few seconds it comes back to you by itself (turn that off with "Re-centre on me after looking around" under Settings > On the map). In the tab, a double click, Home or Space also goes back to what is near you; see [Keys and commands](AP-XI-Radar-Keys-and-commands).

Below the map, beside the buttons, one line says where you are: the map square, your X, Y and Z, and your HP, MP and TP. When the mouse is on the map, the line shows the point under it, with its distance from you and the direction. The word **Paused** shows when the game cannot be read, for instance while you zone. No dot and no name lies under this line or the buttons. In a narrow window the line loses its last parts and is not cut.

Point at a dot to see its name and number, what it is, its HP and how far it is. On the map in the tab no name covers another name, a dot or your own arrow. A name stands around its dot, with a thin line to it where it is not right beside it. Your target and what you hunt come first. What finds no room stands behind a small "+N"; point at it for the rest, or zoom in.

### When there is no picture

Radar needs a map picture to draw the zone itself, and none is included. Then the tab says "Map picture NAME.png is missing. Monsters still show." (point at it and it adds that the picture is not in the map folder, or damaged) with a **Map folder** button. The button opens Settings with the search field already set to "folder". For a zone that has no map at all, the tab says "This zone has no map. Monsters still show around you." The monsters, NMs and ??? spots are drawn around you either way. See [Map pictures](AP-XI-Radar-Map-pictures).

### The map in its own window

![Tick Map window, and the map stands in a window of its own](media/radar-map-window.gif)

Tick **Map window** to have the map in a window of its own, beside the TantaSuite window or instead of it. It has the same map with **Zone maps**, **Legend**, **Flag**, **Follow**, **Whole zone**, **-** and **+**. Close it with its X or take the tick away.

### More, on the map

![The three dots on the map, and the Legend](media/radar-legend.gif)

- **Legend**: what the signs mean.
- **What the map shows**: Settings > On the map.
- **Over the game**: the radar over the game, shown as ON or OFF.
- **Move the radar over the game**: only while it is on.
- **Clear flag**: only while a flag is set.

### Zone maps

![The list of zone maps with its search field](media/radar-zone-maps.gif)

The magnifying glass opens **Zone maps**. "Click a zone to see its map. The ones you were in lately come first." **My position** goes back to where you are. Type in the field ("Zone or its number") to search. A zone with several maps asks which one: **Map 1**, **Map 2** and so on.

### Right click

![The right click menu of the map, and the form for a marker](media/radar-marks-and-markers.gif)

A right click on the map opens a menu for the spot, the monster or the marker under the mouse:

- for a monster: **Mark NAME #number** or **Unmark NAME #number**; for your target: **Mark / unmark my target**
- **Set flag here**, **Add marker here...**, **Mark camp spot here...**, **Add marker at my position...**
- for a marker, with its name in the label: **Edit marker "NAME"...**, **Rename marker "NAME"...**, **Remove marker "NAME"**, **Flag this marker**
- **Clear my marks in this zone (N)** with the number of marks, and **Clear flag**
- **Follow me (re-centre)**, **Zone maps: search, recent**, **Legend**

Which items show depends on what is under the mouse.

### Marks, markers and the flag

- A **mark** is a number on one monster: a white ring with the number above it, on the map and on the radar over the game, until you unmark it. Target a monster and press Ctrl+Alt+T, or right click it.
- A **marker** is your own sign on the map: a name, a note, one of eight icons (pin, star, flag, diamond, circle, square, triangle, cross) and one of eight colours. The form is titled **New marker** or **Edit marker**; **Save** puts it on the map and **Cancel** leaves. Markers belong to a zone and a floor.
- The **flag** is one spot you set for yourself. Its distance and direction show on the bottom line, and an arrow on the edge when it is off the map.

## Hunt

![The Hunt list: a monster is hunted, the choice of lists, NMs here now, placeholders](media/radar-hunt.gif)

The title is "Hunt in" and the zone. One list, and one choice of what is in it, in the box at the left:

| Choice | What is listed |
|---|---|
| **All** | Every kind of monster of this zone |
| **NMs** | Only the notorious ones |
| **NMs here now** | The NMs in view now, nearest first, with their distance, direction and HP |
| **Up now** | What is standing near you now |
| **Hunted** | What you hunt in this zone |
| **Placeholders** | The monsters whose kill makes an NM appear |
| **Times of death** | The times of death XI Radar has taken down |
| **Respawn timers** | The same, as a countdown |

The field next to it searches by name or number ("Name, number, 0x10C or /^Goblin/").

- **Click a row to hunt it**: every spawn of that monster. Click again to stop. A hunted monster is never hidden by the filters.
- **Right click a row** to open it: single spawn numbers (hunt only that one) and, for an NM, its **placeholders** (bright when up), each with its own spawn numbers.
- On the right of each row you read "up" and how far (for example `up, 24y`), "NM", the level (`Lv 12-14`) and the respawn time.

![Times of death, respawn timers, clearing them, and Undo](media/radar-times-of-death.gif)

**Times of death** and **Respawn timers** are camping mode: when an NM or a hunted monster dies in your sight, XI Radar writes down when, and counts to its respawn. While you have a monster targeted, **Record time of death now for ...** takes its time of death down by hand. Click or right click a row: a small menu opens with one item, **Forget this time of death**. The time is forgotten when you choose it. If camping mode is off you read "Camping mode is off: no times of death are taken down." with a button, **Switch camping mode on**.

### More, on Hunt

**Clear the hunt list**, **Clear the times of death of this zone**, **Clear all times of death**, **The hunt list by hand** (Settings > Hunt list) and **Alerts and camping** (Settings > Alerts and camping).

## Undo

In the tab, **Undo** stands beside the answer (on the Map screen: with the buttons below the map) after you clear the hunt list or stop hunting from the Hunt list page, forget or clear times of death, clear the spawn log, clear your marks in a zone or the flag, remove a marker, take out a watch rule, go back to the built-in NM list or press **Discard**, load, save over or delete a profile, or set all options or the keys to their defaults. Later it is behind the three dots (**More**) for two minutes, or until you throw something else away or Radar is loaded again. When something newer stands where the old would go, for instance an NM list you saved since, that Undo is gone. The stand-alone add-on has no Undo.

## NM list

![The NM list: a name is typed, added and waits for Save](media/radar-nm-list.gif)

The list of names XI Radar treats as notorious. It starts with a built-in list, and the list you change is yours. A name with an apostrophe counts with or without it, here, in searches and filters, and in the watch list.

- Type a name in the field ("Find or add a name") and press **Add**, or press Enter. **Add my target** adds the monster you have targeted.
- The field also finds: the list narrows as you type.
- Click a name to **Take it out of the list** or **Hunt it**.
- Changes are kept when you press **Save**; the button says how many changes there are. **Discard** throws them away.
- **More > Sort A to Z** sorts the list. **More > Use the built-in list** goes back to the list that came with XI Radar.

A name you add is only a draft until you press **Save** (the answer says "added NAME (press Save)"). After **Save** it counts at once for the alerts, the radar over the game and the Hunt list.

## Settings

![The Settings screen, its search, and its pages one by one](media/radar-settings.gif)

A search field ("Find an option") over all options, and the pages. Every change counts at once and is kept. All of it is in [Settings](AP-XI-Radar-Settings).

## Overlay: the radar over the game

![The small radar over the game, with larger text, and with a longer range](media/radar-overlay.gif)

The Overlay is a small round radar drawn over the game, centred on your character, which turns with the way you face. It is a map seen from above, with you in the middle. A dot does not stand on the monster you see in the game: it shows which way it is, and how far. Turn on its ring, or keep the range short, and it is easier to read. It shows monsters and ??? spots, with names. Monster names, objects (doors, chests, home points, ??? spots), the highlight and distance of your target, hiding monsters on other floors, the zone name, the walk trail and a hint how to move it are on at first. The other parts are switches on the Overlay screen: NPCs, other players, your party, NMs, labels, a grid, the Vana'diel clock, your coordinates and more.

- **In TantaSuite it is off at first.** Nothing is drawn over the game until you tick **Overlay**. **Alone it is on at first.**
- **It stays behind open windows.** Its dots and names do not cover them.
- **Text size** on the Overlay screen changes all its words. They also grow with the height of your screen.
- **Range** decides how far it looks. A long range puts everything closer together in the middle.
- **Move mode** (`/xiradar move`, Ctrl+Alt+L, or **More > Move the radar over the game**) shows a box: drag the radar, its corner changes the size, the wheel the range. Move mode ends after some idle seconds (15 at first).
- **Reset** (`/xiradar reset`, Ctrl+Alt+K) puts it back in the middle of the screen at its first size.
- A zone map can lie under the dots ("Zone map under the dots").
- It takes the box's colours and letter size in TantaSuite; a colour you chose yourself wins. With Reduce motion nothing blinks or breathes.

![The Overlay is moved, made smaller, and put back to the middle](media/radar-move-overlay.gif)

### The Overlay screen

![The Overlay screen: range, size, text size and opacity first, then the details](media/radar-overlay-screen.gif)

It holds every option of the Overlay: range, size, text size and opacity first, then how it looks and what it shows. You can change them while it is off. **Reset** puts its place, size and range back.

### Alerts

When something you watch for appears, XI Radar can flash the edge of the radar, show a line under the zone name, play a sound and write a line in chat. What raises an alert, the sound, the quiet hours and the watch list are on Settings > Alerts and camping. The watch list takes words or family names such as Goblin, spawn numbers like `#268`, `0x` codes and `/regex/`, with commas between them.

![A hunted monster appears: a line on the screen; then the alert settings](media/radar-alert.gif)

## Alone: the three windows

When XI Radar runs as its own add-on it has windows instead of a tab. Their names are on their title bars.

- **XI Radar**: the Radar window. On its map, an ordinary name that would lie over another is left out (point at the dot to read it); names of hunted monsters, NMs and ??? move to a free place, and in a very tight crowd can still overlap. A row of buttons (**Follow**, **Maps**, **Legend**, the map pack, **Options**) and the tabs **Map**, **PH / NM** and **NM list**. **Options** holds the tick boxes for what the map shows, a range ring (Off, 25y, 50y, 75y) and **Map opacity %**.
- **XI Radar - Hunt**: tabs **All**, **NMs**, **Up now**, **Hunted**, **ToD**, **Timers**, **Alerts** and **Display**.
- **XI Radar settings**: all options in folding sections.

They do the same things as the screens above. `/xiradar lock` locks them in place.
