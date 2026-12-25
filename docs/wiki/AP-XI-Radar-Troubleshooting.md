# AP XI Radar: Troubleshooting

[AP XI Radar](AP-XI-Radar)

This page lists what AP XI Radar says and what to do about it. If something else goes wrong, note what you did and what the tab or the chat said, and tell the project.

## I see dots, but no map of the zone

That is so in this version: there are no zone maps, and map pictures of your own cannot be shown. Earlier test versions had maps of whole zones. The numbers for them came with AP Radar 3 and the map.ini community edition, and I found no licence for them. So I took them out, and I am going to ask. If the answer is yes, zone maps come back. If you see no dots at all, look at the line below the map: **Paused** means that the game cannot be read at this moment, for instance while you zone.

## Nothing is drawn over the game

In TantaSuite the radar over the game is **off at first**. Turn on **Overlay** below the row of screens. Alone it is on at first; `/xiradar overlay on` turns it on.

If it is on and you still see nothing, check the **Overlay** screen: "Opacity", "Range (yalms to the ring)" and "Size (px)", and `/xiradar reset` puts it back in the middle of the screen.

## The dots of the Overlay are not on the monsters

They are not meant to be. The Overlay is a map seen from above, with you in the middle of the screen. If everything sits in one heap on your character, the range is long: choose a shorter **Range** on the Overlay screen, 60 yalms for example.

## The words of the Overlay are too small

Raise **Text size** on the Overlay screen.

## "XI Radar is also loaded as its own add-on, so this one is waiting."

You have XI Radar loaded alone and in TantaSuite. Only one of them can work. Type `/addon unload XIRadar` to use the one in the box, or leave Radar unloaded in the box and keep the add-on.

## "open the TantaSuite window: its Radar tab now shows ..."

You pressed a key or typed a command and the TantaSuite window could not be shown for you. Open the TantaSuite window yourself; the Radar tab is on the screen you asked for.

## A key does nothing

- You were typing, or the chat line was open. Keys never work then.
- **Settings > Keys** shows the state of each key. "taken by something else" means another add-on or a `/bind` holds it. If it is an old bind of XI Radar, press **Take it**.
- "alone is a game key; add Ctrl or Alt": a plain game key such as W or Space is a poor choice for a key of your own.

## "your settings could not be read (...), so this starts from the defaults"

In TantaSuite: the settings file for this character is damaged. XI Radar starts from the first values and does not write over the file until it can read it; the box keeps the damaged one under another name at the next save.

## "could not save your settings and marks"

XI Radar could not write its file. It tries again every 30 seconds and tells you when it worked ("your settings and marks are saved again"). **Save now** under More on Settings tries at once. Until then they are kept in memory for this session.

## "... data file(s) missing; /xiradar reload data after fixing them"

A data file of XI Radar (monster or NM tables) is missing or damaged in its folder. Put the file back, or install XI Radar again, then type `/xiradar reload data`.

## The Hunt list says "Start the game to see this zone's monsters."

The game is not readable yet: no character in a zone. The map says **Paused** at those moments too, for instance while you zone.

## A change to the NM list does not count

It counts when you press **Save** on the NM list screen (the button says how many changes are waiting). **Discard** throws them away.

## Too many alerts, or a sound at night

**Settings > Alerts and camping**: **Mute alert sounds (banners only)**, **Quiet hours (no sound)** with **Quiet from** and **Quiet to**, or switch off what you do not need, such as "Alert: ??? spots in range". **Test the alert** shows what an alert is like.

## The game seems slower with XI Radar

How much XI Radar costs in the game has not been measured yet. **Settings > Everything else > Read the game every (seconds)**: a larger number reads the game less often. Turning off the radar over the game or its parts also lessens the drawing.

## A name is missing on the map

On the map in the tab, a name that finds no free place stands behind a small "+N". Point at it, or zoom in with **+**. In the stand-alone Radar window an ordinary name that would lie over another is left out; point at its dot.

## I threw something away by mistake

In the tab, press **Undo** beside the answer, or find it behind the three dots. See [Using it](AP-XI-Radar-Using-it).

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/tantasuite-releases/issues). Say that it is about **AP XI Radar**. Say which version you have, what you did and what happened.

If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.
