# TantaSuite

**Freedom for your squad: one window in the game, and only the add-ons you want.**

**[Watch the walkthrough video](https://youtu.be/C7bCVevjods)**

[![TantaSuite 0.1.8 walkthrough video](https://img.youtube.com/vi/C7bCVevjods/hqdefault.jpg)](https://youtu.be/C7bCVevjods)

TantaSuite is a free, unofficial box of add-ons for XI Forever Offline **v0.5.0** or **v0.5.7**. Version 0.1.8, an alpha. One small button opens one window, and each add-on you load is a tab in it.

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

> **This is an alpha.** I have used an earlier test build (0.1.7-alpha1) in my own game. The setup keeps a copy of what it changes. How to go back, and when it refuses that: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

**What ran where.** XI Forever v0.5.0: on a test server, with mates and fights, without the game's window. v0.5.7: the files were compared, the offline tests ran with them, and the server was started with TantaSuite in it. I have tried TantaSuite 0.1.8 in the game only briefly, on v0.5.7.

![A drawing with made-up mates, not a screenshot: the button, the tabs, and Camp popped out and put back.](docs/wiki/media/window-tabs.gif)

*A drawing with made-up mates, not a screenshot: the button, the tabs, and Camp popped out and put back.*

## Updated XI Forever past v0.5.7? Roll back

**[Download Return-to-XI-Forever-v0.5.7.bat](https://github.com/SirTanta/tantasuite-releases/releases/download/v0.1.8/Return-to-XI-Forever-v0.5.7.bat)**

**Experimental.** It passed on a copy of the game with a pretend v0.5.8. It has not been run against the real v0.5.8 or on another PC. **Copy your whole game folder somewhere safe first.**

- It works if you updated to v0.5.7 with the launcher and then updated once more. Otherwise it changes nothing, also for a fresh v0.5.7 install.
- Close the game, server and launcher, put the file in your XI Forever Offline folder and double-click it. Windows may warn about a downloaded file.
- Your characters come back as they were just before that last update, so play since then does not carry over. It asks before it starts and downloads v0.5.7 from XI Forever.
- Not right afterwards? Run **Undo rollback to v0.5.7.bat** in your game folder.
- Then install TantaSuite again, and do not press Update.

SHA-256: `c2e7b2a062ae6ed34609ac32a8263d28788f4d593f001817e0505c30d334c0c4`

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. Its page: [TantaSuite](https://github.com/SirTanta/tantasuite-releases). Help for all of it: [the wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | In the wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

## What it is

TantaSuite is one window inside the game with add-ons as tabs. They help you play XI Forever Offline with a squad: tell each mate what to do, call and save squads, hold a camp, meet other adventurers, see monsters on a map, and get advice for the monster you fight. You choose which add-ons you want, and one setup installs them and takes them back.

## Why

TantaSuite started because I play XI Forever Offline and wanted to do my own thing, with the freedom and flexibility to build the squad play I had in mind: mates that stand where they should, chain skillchains, sing the right songs and answer when you talk to them, all from one window. I build for my own play first and share it with anyone who wants the same.

## What you need

- XI Forever Offline **v0.5.0** or **v0.5.7**, both the game and the server, on Windows. The setup does not install on another version.
- New squad mates, for the add-ons that play mates. Classic mates and Trusts are left alone.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest, any other place works too.
3. Start **TantaSuite Setup.bat**. Switch the add-ons you want to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and the add-ons you want are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup.

New here? [Your first evening](https://github.com/SirTanta/tantasuite-releases/wiki/Walk-through) takes you through it step by step.

More: [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install). If you have a separate Gambits Revamped or Wayfarers, read it before you start.

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup. It takes back all changes at once, after one yes.

More: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

## Known limits

- **Camp:** how your mates behave at a camp still has bugs. I am working on them.
- **Sneak Attack and Trick Attack:** how they work together still has bugs. I am working on them.
- Only for XI Forever Offline v0.5.0 and v0.5.7. Update and Repair in the launcher move the game to its newest version, and TantaSuite does not install there.
- Only New mates can be taken.
- The setup changes no program file of XI Forever. After your yes it writes ticks and start lines in the launcher's lists. The ways back take them out again.
- Expect rough edges.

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

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta. TantaSuite is **not** made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Thank you to the XI Forever team, whose squads, menus and server this stands on, and to Phoenix and LandSandBoat.

The source code of this release is in the file `TantaSuite-0.1.8-source.zip`, beside the download. It is under the GPL-3.0, like the release itself.

Free software under the GPL-3.0, see [LICENSE](LICENSE) and [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md). Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
