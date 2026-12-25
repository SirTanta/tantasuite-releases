# AP XI Radar: Settings

[AP XI Radar](AP-XI-Radar)

Open **Settings** on the Radar tab (or `/xiradar settings`, or Ctrl+Alt+U). Every change counts at once and is kept. About a second after the last change it is written to your settings file; if that fails, XI Radar tries again every 30 seconds and says so.

Top of the screen:

- **Find an option**: type a few letters of an option or a page; only what fits is shown.
- **Overlay radar (over the game)**: the switch for the radar over the game. In TantaSuite it is off at first.
- the pages below. Click one to open it; **Back** returns.
- **More**: **Save now** and **All options to defaults**.

Alone, the same options are in the window **XI Radar settings**, in folding sections: Display, Overlay settings, Overlay extras, Triggers (alerts), Info panel and objects, Custom ranges (spell, ability, weapon), Refresh and smoothing, Settings profiles, Hunt list, Map pack, Map version for this zone, Keys and Other. The words of the options are the same.

A switch is shown as ON or OFF. A number is a slider. A choice is a list. A colour is typed as `#rrggbb` (for instance `#ffe14a`); text that is not a colour is not used, and ours stays.

## Over the game (the Overlay screen)

The radar over the game: what is on it, where it stands, how it looks.

**Where it stands and how big**

| Option | Default |
|---|---|
| Overlay radar (over the game) | OFF in TantaSuite, ON alone |
| Range (yalms to the ring) | 60 (10 to 300) |
| Opacity | 0.95 |
| Zone map under the dots (0 = 50% when the map extra is on) | 0 |
| Dark tint inside the ring | 0 |
| Overlay rotates with my facing (heading up) | ON |
| Center on me (ring around the character at the screen centre) | ON |
| Offset from the screen centre, x (px) | 0 |
| Offset from the screen centre, y (px) | 0 |
| Left edge when not centred (px) | 300 |
| Top edge when not centred (px) | 200 |
| Size (px) | 360 (160 to 2000) |
| Other floors: hide monsters further above or below than (yalms, 0 = off) | 8 |
| Vertical axis of the feed | z |
| Max monster names (nearest first; target, NMs and ??? always) | 12 |
| Marker size | large (small, medium, large) |
| Text size (13 = normal; grows with the screen) | 13 (10 to 26) |
| Ring width (px) | 3 |
| Ring colour | #ffe14a (the theme's colour until you choose one) |
| Outline on dots | ON |
| Shadow behind labels | ON |
| Move mode ends after this many idle seconds | 15 |

**Which parts are drawn.** One switch for each part. At first twelve are on: Monster names next to the dots; Objects and points of interest; Zone name; Walk trail; Move and re-center hint; Hide monsters on other floors; Highlight my target; Show target distance; Objects: gates, doors and other objects; Objects: treasure chests; Objects: home points, junctions, guides; and ??? placeholders and unnamed spots. The others are off.

- Objects and points of interest (??? markers: doors, gates, chests, home points)
- Objects: gates, doors and other objects
- Objects: treasure chests
- Objects: home points, junctions, guides
- ??? placeholders and unnamed spots
- Monster names next to the dots
- Show level next to the name
- Highlight my target (ring, name, arrow at the rim)
- Show target distance
- Hide monsters on other floors (above or below you)
- Show NMs and ??? on other floors
- Zone name
- Walk trail (where you came from)
- Move and re-center hint
- Ring (the outer circle)
- Second range circle and centre cross
- Range rings (visible range, spell and weapon reach)
- Facing cone
- Compass letters, tick marks and N marker
- Info box (job, target, respawn)
- My HP / MP / TP readout in the info box
- Click-through badge
- NPCs
- Other players
- Party and alliance
- NM, hunted and placeholder highlight
- Labels (names, distance, casting, HP bars)
- Target line and target circle
- Grid lines (every 20 yalms)
- Vanadiel clock
- My coordinates
- Scale text (ring = N yalms)
- Camping timers
- Map markers and flag
- Zone map under the dots

**What it says about monsters and alerts**

- HP bars under monsters (with the Labels extra)
- Distance after names
- Show IDs (#target index)
- Aggro ring on monsters that aggro
- Link ring on monsters that link
- Sight / sound detection range rings
- Show what monsters cast
- Show what monsters use (abilities)
- Player names
- Show all ??? as before (ignore the server data)
- Camping timer colour
- Target panel in the info box
- Hide the target panel while engaged
- Range ring around me (yalms, 0 = off)
- Flash the ring edge on alerts
- Alert label on the overlay
- Alert text seconds

**Its place**: **Move and size it** starts Move mode; **Back to the middle** puts the radar back in the middle of the screen.

## On the map

What the map shows, filters, map packs and folders.

- Show other players
- Party members only
- Show player names
- Show monsters
- Show NPCs
- Show names
- Show IDs (spawn numbers) on labels
- HP bars on monsters
- Distances on hunt / NM / ???
- Line to target
- Hide other floors
- Ring around aggressive monsters
- Dashed ring around linking monsters
- Aggro range circles (approximate)
- Hide objects and doors (door, gate, lamp, switch...)
- Movement trail
- FFXI map grid (A-O, 1-15)
- Re-centre on me after looking around
- Standard maps folder (empty = XIRadar/maps)
- Map packs folder (empty = XIRadar/packs)

**Size and range**

- **Range ring**: Off, 25y, 50y or 75y around you.
- **Size of markers**: 0.5x to 2.5x.
- **Map opacity %**: 20 to 100.
- Rings of a fixed reach around you: listed only when some came over from an older XI Radar, each with its own ON or OFF. Over the game they show while "Range rings (visible range, spell and weapon reach)" is on.

**Filters.** One line each for **Monsters**, **NPCs** and **Players**: a mode (**no filter**, **show only**, **hide**) and a text of words, `#spawn` numbers, `0x` hex codes or `/regex/`, with commas between them, such as `Goblin, #268, /^Orc/`. What you hunt is never hidden. A text that cannot be read is told under the line.

**Map packs.** **Map pack for all zones** chooses the picture set; a pack that is not installed is marked "(not installed)" and zones without that pack keep the standard map. **Version for (zone)** appears for the zone the map shows when it has more than one picture set; **Default (the pack for all zones)** goes back. Zones you gave a version of their own are listed below; click one to put it back on the pack for all zones. **Look for map files again** (or `/xiradar reload data`) after you add pictures. See [Map pictures](AP-XI-Radar-Map-pictures).

## Alerts and camping

What raises an alert, the watch list, the sounds, the spawn log.

| Option | Default |
|---|---|
| Camping mode: time of death timers | ON |
| Track every monster, not only NMs and hunted | OFF |
| Alert (flash + sound) for hunted monsters | ON |
| Spawn alerts on | ON |
| Alert: every NM (NM list) | ON |
| Alert: hunted monsters | ON |
| Alert: placeholders of hunted NMs | ON |
| Alert: ??? spots in range | ON |
| ??? alert range (yalms) | 100 |
| Alert: other players coming near | OFF |
| Player alert range (yalms) | 60 |
| Alert when a ToD timer reaches its respawn time | ON |
| Alert sound | chime (chime, beep, ding, alarm, low, none) |
| Alert volume | 0.7 |
| Mute alert sounds (banners only) | OFF |
| Flash the radar edge on an alert | ON |
| Alert label on the radar and overlay | ON |
| Alert line in the chat log | ON |
| Alert banner stays (seconds) | 8 |
| Repeat the alert while it stays up | OFF |
| Repeat every (seconds) | 60 |
| Quiet hours (no sound) | OFF |
| Quiet from (HH:MM) | 23:00 |
| Quiet to (HH:MM) | 07:00 |

Times need the form HH:MM, 00:00 to 23:59. What you type stays in the field while it is not a time yet, and is only used when it is one.

**Test the alert** shows and plays an alert so you can hear and see it. "(quiet now)" shows beside it during quiet hours.

**Watch list.** Rules of your own. Each rule is a row you can switch ON or OFF with a click, or take out with a right click. To add one, type the words (`Goblin, #268, /^Orc/`), choose the kind (**monster name / family**, **??? spots**, **any NM**, **player(s)**), the sound, tick or untick **Label**, and press **Watch for it**. No words means any player, NM or ???.

**Spawn log, newest first.** The last alerts, with the time. **Clear the log** empties it.

The alert sounds are made by XI Radar itself; there are no recordings.

## Hunt list

Everything you hunt, in every zone. Type a name ("Name of a monster") and press **Add**, or press **Add my target** (it appears when you have a target). Each row shows the name, with its spawn number if you hunted one spawn only, and "everywhere" or the zone. Click a row to stop hunting it. **Clear all** empties the list. You can also hunt from the [Hunt screen](AP-XI-Radar-Using-it).

## Keys

Which key opens or switches what. See [Keys and commands](AP-XI-Radar-Keys-and-commands). **Default keys** puts them back.

## Profiles

Keep the settings under a name and load them again. Type a name and press **Save the current settings**. Click a profile in the list to **Load** it, **Save the current settings over it** or **Delete** it.

## Everything else

- **Read the game every (seconds)**: how often the game is read (0.05 to 2; 0.2 at first). A larger number costs less.
- **Save now**
- **All options to defaults**: every option and every key back to the first value. Your lists, filters and profiles stay, and so do your marks and markers. In the tab, **Undo** brings the settings back.

If the settings cannot be saved at all this session, the page says "(not saved this session)".
