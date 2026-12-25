# TantaSuite

**Freedom for your squad: one window in the game, and only the add-ons you want.**

TantaSuite is a free, unofficial box of add-ons for **XI Forever Offline v0.5.0**. Version 0.1.7, an alpha. One small button opens one window, and each add-on you load is a tab in it.

> **This is an alpha.** I have used an earlier test build (0.1.7-alpha1) in my own game. This version was tested outside the game only. Everything the setup does can be taken back.

![A drawing with made-up mates, not a screenshot: the button, the tabs, and Camp popped out and put back.](docs/wiki/media/window-tabs.gif)

*A drawing with made-up mates, not a screenshot: the button, the tabs, and Camp popped out and put back.*

**The download is not public yet.** When it is, it stands on the [Releases page](https://github.com/SirTanta/tantasuite-releases/releases).

## What it is

TantaSuite is one window inside the game with add-ons as tabs. They help you play XI Forever Offline with a squad: tell each mate what to do, call and save squads, hold a camp, meet other adventurers, see monsters on a map, and get advice for the monster you fight. You choose which add-ons you want, and one setup installs them and takes them back.

## Why

TantaSuite started because I play XI Forever Offline and wanted to do my own thing, with the freedom and flexibility to build the squad play I had in mind: mates that stand where they should, chain skillchains, sing the right songs and answer when you talk to them, all from one window. I build for my own play first and share it with anyone who wants the same.

## What is in it

You choose which ones to install.

| Add-on | Version | What it is for |
|---|---|---|
| [Gambits Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) | 0.2.16 | Tell each mate what to do and when. Gear sets are in here too. |
| [Squads Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) | 0.1.4 | Call, dismiss, recall, and saved squads. |
| [Camp Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) | 0.1.8 | Pick a spot. Your mates hold it, pull, fight and rest. |
| [Wayfarers](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) (preview) | 0.1.7 | Meet the other adventurers of your world and ask them along. |
| [AP XI Radar](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | 0.1.6 | Nearby monsters, zone maps, hunts and spawn alerts. |
| [Tactician](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) (TantaTac) | 0.2.10 | What a monster is weak to, and lines to match. |

## What you need

- XI Forever Offline **v0.5.0**, both the game and the server, on Windows. The setup does not install on another version.
- New squad mates, for the add-ons that play mates. Classic mates and Trusts are left alone.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch the add-ons you want to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and the add-ons you want are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

More: [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install). If you have a separate Gambits Revamped or Wayfarers, read it before you start.

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

More: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

## Known limits

- Only for XI Forever Offline v0.5.0. Update and Repair in the launcher move the game to its newest version, so take TantaSuite out first.
- Only New mates can be taken.
- The setup changes no program file of XI Forever. After your yes it writes ticks and start lines in the launcher's lists. Rollback puts them back.
- This version has not been played in the game yet, so expect rough edges.

More: [Known issues](https://github.com/SirTanta/tantasuite-releases/wiki/Known-issues).

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/tantasuite-releases/issues). Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification). Not every step is done for it yet.

## The add-ons' own pages

| What | Releases | Wiki |
|---|---|---|
| Gambits Revamped | [gambits-revamped-releases](https://github.com/SirTanta/gambits-revamped-releases) | [wiki](https://github.com/SirTanta/gambits-revamped-releases/wiki) (not public yet) |
| Squads Revamped | [squads-revamped-releases](https://github.com/SirTanta/squads-revamped-releases) (not public yet) | [wiki](https://github.com/SirTanta/squads-revamped-releases/wiki) (not public yet) |
| Camp Revamped | [camp-revamped-releases](https://github.com/SirTanta/camp-revamped-releases) (not public yet) | [wiki](https://github.com/SirTanta/camp-revamped-releases/wiki) (not public yet) |
| Wayfarers | [wayfarers-releases](https://github.com/SirTanta/wayfarers-releases) (not public yet) | [wiki](https://github.com/SirTanta/wayfarers-releases/wiki) (not public yet) |
| Tactician (TantaTac) | [tantatac-releases](https://github.com/SirTanta/tantatac-releases) (not public yet) | [wiki](https://github.com/SirTanta/tantatac-releases/wiki) (not public yet) |
| XI AP Radar, the separate program | [xi-radar](https://github.com/SirTanta/xi-radar) | |
| AP XI Radar, the add-on | TO CONFIRM (not public yet) | TO CONFIRM (not public yet) |

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta. TantaSuite is **not** made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Thank you to the XI Forever team, whose squads, menus and server this stands on, and to Phoenix and LandSandBoat.

The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download. It is under the GPL-3.0, like the release itself.

Free software under the GPL-3.0, see [LICENSE](LICENSE) and [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md). Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
