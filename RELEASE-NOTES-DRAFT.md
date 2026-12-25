# TantaSuite 0.1.7 (alpha)

One window inside the game with add-ons as tabs, for playing XI Forever Offline with a squad. You choose the add-ons, and one setup installs them and takes them back.

For XI Forever Offline v0.5.0. **Not released.** TO CONFIRM: date and SHA-256 of `TantaSuite-0.1.7.zip` and `TantaSuite-0.1.7-source.zip`.

> **This is an alpha.** I have used an earlier test build (0.1.7-alpha1) in my own game. This version was tested outside the game only.

## What TantaSuite does

This is the first public release, so this part describes everything. The part after it says what changed since the test builds.

**The setup**
- One window with an ON or OFF switch for each add-on. **Install selected** installs, updates or removes until the game matches your switches. It checks its files afterwards and can open the launcher.
- **Rollback** takes back the last change, **Back to how it was before TantaSuite** takes back all of them after one yes. **Repair**, **Check** and **Remove** are there too.
- It changes no program file of XI Forever. After your yes it writes ticks and start lines in the launcher's lists. Your settings and lists stay.
- It finds older, separate versions of my add-ons, switches them off if you want, and on again when you go back.

**The window**
- One small button opens one window. Each add-on you load is a tab. A tab can be popped out into a window of its own, and each tab keeps its size.
- The **Add-ons** page loads and unloads add-ons and remembers your list. `/suite load` and `/suite unload` with a name do the same.
- **Safe mode** or `/suite safe` unloads everything at once and gives your mates back to XI Forever. Your list is kept.
- Eight themes, text size, spacing, see-through, the game's own font, and **Reduce motion**. A padlock keeps a window where it is.
- The squad bar shows your mates as portraits with job and level.

**In the background**
- Add-ons can share a mate: one walks, another one acts. What no add-on does stays with XI Forever.
- When an add-on has trouble with one mate, only that mate goes back to XI Forever, and TantaSuite says so.
- When two sessions in a row end within ten minutes of an add-on starting, TantaSuite does not start that add-on by itself the next time.
- Loading an add-on switches off the one that does the same job, for example XI Forever's own Gambits, and switches it on again when you unload mine.
- Ask for a spell in party chat ("can i get a regen?", "haste all", "mira haste me"). The mate who can cast it does so, or says why not.

**The add-ons.** Each has complete notes of its own.
- **[Gambits Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) 0.2.16:** tell each mate what to do and when, one line at a time, for spells, songs, abilities, weapon skills, medicine and places to stand. Every line has its own switch, and OFF means never. The **Gear** tab wears sets for you. Gear changes numbers only, never the look.
- **[Squads Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) 0.1.4:** call, dismiss and recall your mates, saved squads, a profile for each mate, Attack my target and Stop, bot players into your squad, and job changes.
- **[Camp Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) 0.1.8:** pick a spot. Your mates hold it, pull what you ticked, fight there, and rest between fights.
- **[Wayfarers](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) 0.1.7 (preview):** find the PNPCs of your world, let them join you, fill a party or an alliance, and give orders and waymarks.
- **[AP XI Radar](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) 0.1.7:** a map of what is around you, a hunt list with respawn times, alerts, and a radar over the game.
- **[Tactician](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) 0.2.12 (TantaTac in the setup):** what a monster is weak to, lines for GambitsRevamped to match, skillchains, camps for your level, and mates who answer in party chat.

## New and changed since the test build 0.1.7-alpha1

**New**
- Ask for a spell in party chat, also while my add-ons play your mates. "haste all" waits for the spell to be ready again and reaches everybody. A mate who has fallen or sleeps is passed over for one who can.
- Squads: **Attack my target**, **Stop**, the order of **Call all**, **Add a bot player**, **Change job**.
- What TantaSuite switched off comes back when you unload my add-on, in safe mode, and when TantaSuite ends. What you had switched off yourself stays off.
- An add-on can leave the levels out of the squad bar. They stand in the tooltip then.
- Camp takes several kinds of monster to pull, and shows your mates as portraits.
- Wayfarers: **Fill my alliance** also asks PNPCs in other areas, and asks what you want them for.
- Radar: larger words over the game. It stays behind open windows.
- Tactician: people around you can answer in /say, off at first.

**Changed**
- A spell you switched OFF for a mate stays off, also when you ask for it in party chat. Another mate casts it, or you are told that it is switched off.
- While Squads is loaded, XI Forever's own Call and Dismiss say that Squads does this now. The rest of its menu works, and all of it is back when you unload Squads.
- A Thief comes up to about one yalm nearer at very small monsters, and behind the tank for Trick Attack, to be in reach.
- Tactician puts no line into GambitsRevamped before you press **Use these**.

**Fixed**
- After a fight with GambitsRevamped, healers and mages could stay behind when you walked off.
- At a camp, a mate placed by a gambit stepped back and forth and kept putting the weapon away.
- Lines from the window to the server were lost when several add-ons were busy, so a press could do nothing.
- When the power went off while the setup wrote a file, the install could not always be started again.
- Unloading an add-on right after loading it could leave XI Forever's own add-on off.
- Wayfarers said a wrong number while an alliance was still filling up, counted somebody who had logged out, and gave the wrong reason for who is below the level of Dynamis.
- After one refused walk at a camp a mage could stay beside the monster for the whole fight, and a fighter could start many seconds late.
- Radar: on screens higher than 1080 lines the words over the game were far too large.
- A mate played by XI Forever who had to wait for a spell kept one of yours from casting it at once when you asked in party chat.
- My add-on and XI Forever's own could run together for a moment when the game was stuck. On a full disk XI Forever's stays on, and TantaSuite says why.
- At a camp, a mate whose gambit put the mate far from the monster was pulled back after 20 seconds and went to and fro, with the weapon away and out again. Now the mate stays there. Tested offline; the test server run is TO CONFIRM.
- What TantaSuite switched off, such as XI Forever's own Gambits, could stay off when the game ended in the moment it was coming back. Now it is written down until it is really there.
- With everything unloaded and the window shut for two minutes, `/suite load` put TantaSuite into safe mode. Now it loads.
- With Classic mates, XI Forever's own Dismiss could be held back. Now it always works.
- Squads: when a mate's new support job was refused, the main job stayed changed. Now both go back.
- AP XI Radar: the badge stays inside the radar at every screen size, and long names stay inside their box.
- Tactician: an answer of Ollama with an accent or a curved quote is used now. An accent you type yourself in the game still reaches Ollama as a question mark.
- After **Recall all**, the tab of GambitsRevamped no longer says for a moment that there are no gambits for a mate's job.
- XI Forever's squad chat could stay off after Tactician was unloaded. It comes back by itself at the next load.

**Not tried yet.** Nothing of this version was played in the game. Sneak Attack and Trick Attack at a camp, and changing area or logging out while PNPCs are on their way to you, were not tried on a test server either.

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
