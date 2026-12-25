# TantaSuite 0.1.7 (alpha)

One window inside the game with add-ons as tabs, for playing XI Forever Offline with a squad. You choose the add-ons, and one setup installs them and takes them back.

For XI Forever Offline v0.5.0. **Not released.** TO CONFIRM: date and SHA-256 of `TantaSuite-0.1.7.zip` and `TantaSuite-0.1.7-source.zip`.

> **This is an alpha.** I have used an earlier test build (0.1.7-alpha1) in my own game. This version was tested outside the game only.

## What is in it

- **Gambits Revamped 0.2.14:** tell each mate what to do and when. The gear sets are in here too.
- **Squads Revamped 0.1.4:** call, dismiss, recall, and saved squads.
- **Camp Revamped 0.1.4:** your mates hold a spot, pull, fight and rest.
- **Wayfarers 0.1.6 (preview):** meet the other adventurers of your world and ask them along.
- **AP XI Radar 0.1.5:** nearby monsters, zone maps, hunts and spawn alerts.
- **Tactician 0.2.6 (TantaTac):** what a monster is weak to, and lines to match.

## What is new

The box and the setup:

- The setup window is compact: one row for each add-on with an ON or OFF switch.
- TantaSuite_Core and each add-on you choose have their own entry under OPTIONS, Addons in the launcher. An update keeps your ticks.
- Setup checks the files after an install and can then open XI Forever from the same window.
- "Back to how it was before TantaSuite" takes back all changes at once, after one yes.
- If the power goes off in the middle of an install, you can start the install again. It puts everything back first and then installs.
- Loading an add-on switches off the add-on that does the same job, for example XI Forever's own Gambits. It is switched on again when you unload mine, in safe mode and when TantaSuite ends. TO CONFIRM in the game.
- Ask for a spell in party chat ("can i get a regen?") and the mate who can cast it does so, or says why not. A spell you switched OFF for a mate stays off, also when you ask. TO CONFIRM after the server test.
- What you press in the window reaches the server more surely, because the lines are sent with a little more room between them.
- Each tab keeps its own window size. A padlock, or `/suite lock`, keeps a window where it is.
- `/suite load` and `/suite unload` with the name of an add-on do the same as its buttons.
- If two sessions in a row end within ten minutes of an add-on starting, TantaSuite does not start that add-on by itself the next time.

The add-ons:

- **Gambits:** a fighter's place is never farther out than the game lets them hit from. When another add-on has the walking of a mate, Gambits says so.
- **Squads:** Attack my target and Stop, the order of "Call all", add a bot player, change a mate's jobs. TO CONFIRM after the server test. While Squads is loaded, XI Forever's own Call and Dismiss say that Squads does this now.
- **Camp:** mates take the places their gambits give them and stay on them, tick several kinds of monster to pull, and your mates as portraits.
- **Wayfarers:** the Party Finder puts the PNPCs nearest to your level first. "Fill my alliance" looks in the whole world and asks what you want them for.
- **AP XI Radar:** larger words over the game, and the radar stays behind open windows.
- **Tactician:** people around you can answer in /say, off at first. Call-outs name two of your mates. The first page names what is switched off.

## Known limits

- Only for XI Forever Offline v0.5.0.
- Only New mates can be taken. Classic mates and Trusts are left alone.
- Wayfarers: a part of it can keep running for about two minutes after you unload it.
- Tactician: your mates answer with written lines only. No online chat service can be connected, and there is no key to enter.
- AP XI Radar: no map pictures are included.
- Not every job has been played.
- Before you change a mate's job: if you have not unlocked the mate's present job yourself, the mate cannot go back to it until you have. That is XI Forever's rule.

More: [Known issues](https://github.com/SirTanta/tantasuite-releases/wiki/Known-issues).

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/tantasuite-releases/issues). Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How this release was checked

TO CONFIRM. The result of each step stands on the page [Verification](https://github.com/SirTanta/tantasuite-releases/wiki/Verification).

## Install and the way back

1. Close the game and the launcher.
2. Unpack the whole ZIP and start **TantaSuite Setup.bat**.
3. All six add-ons stand on **ON**. Switch the ones you do not want to **OFF** and press **Install selected**.

Keep the unpacked folder. To go back, type `/suite safe` in the game, or use **Rollback** or **Back to how it was before TantaSuite** in the setup. The steps are in [Install](https://github.com/SirTanta/tantasuite-releases/wiki/Install) and [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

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

## Credit and licence

The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download. It is under the GPL-3.0, like the release itself.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

I am SirTanta and I make TantaSuite on my own. It is not made or supported by the XI Forever team or by Square Enix. Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix.
