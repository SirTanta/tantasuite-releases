# Gambits Revamped

**Tell each mate what to do and when, one line at a time.** Version 0.2.16 in TantaSuite 0.1.7.

## Where it comes from

GambitsRevamped started from **Gambits**, XI Forever Offline's own add-on (version 0.2.2). The window, the job tabs, and Export and Import began there, and its authors keep their rights to them. The squad mates themselves are the work of the XI Forever Offline team. The rules for what a mate can do are partly code from their server, and the game data behind the lists was read from its files. Gear for mates follows XI Forever's own gear sets: the moments and their words, the rules for pieces that do not go together, and which stats count. That server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. Four colour themes come from **FFXIPort** by wildthing.

I rebuilt and extended it. My part: many more conditions and actions, places to stand, skillchains between mates, gear sets and rules for your own character, and its place in TantaSuite. Thank you to all of them. The XI Forever Offline team did not make GambitsRevamped and does not support it: please bring problems with it to me, not to them. The full list is in [LICENSE-AND-CREDITS](https://github.com/SirTanta/gambits-revamped-releases/blob/main/LICENSE-AND-CREDITS.md).

GambitsRevamped is a part of **[TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases)** (not public yet).

The full list: [licence and credits](https://github.com/SirTanta/tantasuite-releases/blob/main/LICENSE-AND-CREDITS.md).

A gambit is one line: a target, a condition and an action, such as "Ally under 50% HP: Cure". Your mate goes down the list and does the first line that fits.

> This version was tested outside the game only, on a stand-in for the game.

![A drawing with made-up mates, not a screenshot: five mates become active, and are given back to XI Forever.](media/gambits-activate.gif)

*A drawing with made-up mates, not a screenshot: five mates become active, and are given back to XI Forever.*

## First steps

1. Load **GambitsRevamped** in the TantaSuite window. It is called **Gambits** there.
2. Pick a mate in the bar at the top.
3. Look at the list. Ready-made lists come with every job.
4. Press **Activate**. From then on the lines decide what that mate casts and uses, and when.
5. Press **Stop** or **Deactivate Gambits Revamped**, or unload GambitsRevamped, and XI Forever plays the mate again. This also works in a fight.

## What it does

- Every gambit has its own switch. **OFF means never.**
- Lines for spells, songs, abilities, weapon skills and medicine.
- Lines that place a mate, for example behind the foe or in the caster line. Pull lines are there but have not been tested.
- When another add-on, such as Camp, has the walking of a mate, GambitsRevamped says so.
- A New mate with no line about where to stand keeps the distance of the job in a fight.
- **Import from XI Forever** brings one of your own Rule Sets, or a share code, in as a new list with every gambit OFF.
- The mates you picked are picked again after a login.
- With [Tactician](Tactician) loaded, it can offer lines for the monster you fight. They are not saved in your list.

You can also ask in party chat, for example "can i get a regen?". The mate who can cast it does so, or says why not. If you switched that spell OFF for a mate, that mate does not cast it, also when you ask: another mate does, or you are told that it is switched off. TO CONFIRM after the server test.

XI Forever goes on doing the rest for a mate: joining the fight, resting and food, unless a line of yours says otherwise.

## Gear

The **Gear** tab is part of GambitsRevamped. There is no separate Gear add-on to install.

- Sets for the right moment, with a piece picker, search and details.
- Gear of your **mates** changes stats only, never how they look. Weapons, set bonuses, augments and max HP and MP do not change.
- Your **own** gear can swap too, from your sets or your own GearSwap file. A switch says which one dresses you.

None of the Gear tab has been checked in the game.

## Good to know

- It runs **New** mates only. Classic mates stay with XI Forever.
- If the older, separate Gambits Revamped is still switched on, this one does nothing until it is off. See [Install](Install).
- If nobody acts and the tab shows **Let them act**, your squad was told to stand still. Press it once.
- Turning a mate to face something is not offered for New mates.
- **Report a problem** in Options opens a page of the separate Gambits Revamped, not one for TantaSuite.

## The separate Gambits Revamped

The older, separate edition has its own window and its own installer: [gambits-revamped-releases](https://github.com/SirTanta/gambits-revamped-releases). Use one of the two, not both.

## More

This page is a summary. Every button and setting is explained on the pages of the add-on itself:

- [The Gambits Revamped wiki](https://github.com/SirTanta/gambits-revamped-releases/wiki) (not public yet)
- [Gambits Revamped, releases](https://github.com/SirTanta/gambits-revamped-releases)
