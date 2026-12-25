# AP XI Radar

**A map of what is around you, and a list of what you are hunting.** Version 0.1.9, for XI Forever Offline **v0.5.0** and **v0.5.7 (TO CONFIRM)**.

> **This is an alpha.** I have used an earlier test build in my own game. This version, 0.1.9, was tested outside the game only. What it costs in speed has not been measured.

![The Map screen: near you, closer, the whole zone, and back](media/radar-map.gif)

*A drawing with an invented island and made-up people and places, not a picture from the game.*

## What it is

AP XI Radar draws a map of what is around you inside the game, and keeps a list of what you are hunting. It shows monsters, notorious monsters (NMs), NPCs, players, doors and chests near you, tells you when something you watch for appears, and counts down to the next respawn. It only looks: it never moves you, targets anything or attacks.

It runs as a tab of TantaSuite, or alone as the Ashita add-on `XIRadar`, from the same folder. The desktop program [XI AP Radar](https://github.com/SirTanta/xi-radar) is a product of its own with its own window. These pages are about the add-on.

It is one of the add-ons of [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet).

## Where it comes from

AP XI Radar follows **AP Radar** by **Apnea**. It began as a replacement for AP Radar 3 and keeps its spirit and many of its features. Where a map picture belongs in the world, and part of the list of notorious monsters, come from AP Radar 3. Its map numbers name themselves the **map.ini community edition** and point to the FFXIclopedia page of **Themanii**. Thank you to Apnea, to the makers of that edition and to the players who measured the maps by hand.

Monsters, levels, respawn times, placeholders and objects were read from the data of the **XI Forever Offline** server, which stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. The optional sharper maps are by the **[Remapster project](https://github.com/AkadenTK/remapster_maps)**, CC BY-SA 4.0. They are not included, and neither is any other map picture. **Ashita**, by atom0s and the Ashita team, runs the add-on.

My part is the add-on itself. Thank you to all of them. None of them made it or supports it: please bring problems with it to me.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: see what is around me, and hunt what I like, without leaving the game.

## Start here

| Page | What is in it |
|---|---|
| [Install](AP-XI-Radar-Install) | With the TantaSuite setup, or alone. Update and remove. |
| [Using it](AP-XI-Radar-Using-it) | The map, the Hunt list, the NM list, the radar over the game, markers. |
| [Settings](AP-XI-Radar-Settings) | Every page and every option you see. |
| [Keys and commands](AP-XI-Radar-Keys-and-commands) | The keys, what they open, and `/xiradar`. |
| [Map pictures](AP-XI-Radar-Map-pictures) | Why none are included, and where to put them. |
| [Troubleshooting](AP-XI-Radar-Troubleshooting) | What a message means and what to do. |
| [Coming from an older Radar](AP-XI-Radar-Coming-from-an-older-Radar) | The older add-on and the separate program. |
| [Changes](AP-XI-Radar-Changes) | What changed, version by version. |

## Good to know

- No map pictures are included. They belong to the game and to their authors. Without them you still see every monster as a dot.
- Levels, respawn times and placeholders are those of XI Forever v0.5.0. They are the same in v0.5.7.
- Dynamis shows no placeholders.
- Use this or the desktop program XI AP Radar, not both together. Both draw a radar over the game and use the same keys.
- The **How to use** button in Settings opens a page that is not public yet.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](Verification) of this wiki. Not every step is done for it yet.

## Part of TantaSuite

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The first page of this wiki](Home)

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

It is not made by or affiliated with Apnea. Whose work it stands on is at the top, under **Where it comes from**.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
