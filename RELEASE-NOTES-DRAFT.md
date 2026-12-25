# TantaSuite 0.1.8 (alpha, pre-release)

**Not released. A draft.** For XI Forever Offline **v0.5.0** and **v0.5.7** (not yet tried on a v0.5.7 server). Everything below was tested on v0.5.0, unless it says otherwise.

> **This is an alpha.** It is for people who like to try things early and know that some of it is unfinished. The setup keeps a copy of every file it changes, and one button takes everything back.

## Where it comes from

TantaSuite is made for **XI Forever Offline** and would not exist without it. It uses the squad mates, the player NPCs and the game server that the XI Forever Offline team built. That server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. Some parts of my code are taken from theirs and changed; all of it is GPL-3.0. Four colour themes come from **FFXIPort** by wildthing. **Ashita**, by atom0s and the Ashita team, runs the add-ons. The box, the setup and the changes are mine. Thank you to all of them. The XI Forever team did not make TantaSuite and does not support it: please bring problems with it to me, not to them.

Every add-on has its own story and its own thanks, on its page: [GambitsRevamped](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped), [Squads](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped), [Camp](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped), [Wayfarers](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers), [AP XI Radar](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar), [Tactician](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician).

## What works and was tested

| What | Where it was tested |
|---|---|
| Install over an older version, Check, Rollback, and all the way back | Offline, on copies of a real game folder with nine earlier changes in it. An earlier version also on my own game |
| Taking a mate, giving the mate back, calling everybody back | On a test server. One mate once in the game, with 0.1.7-alpha1 |
| Everybody comes along after a fight, also a mate who slept | On a test server |
| A camp: mates keep their place and the weapon stays out, together with GambitsRevamped | On a test server |
| A spell you switched off for a mate stays off, also when you ask for it | On a test server |
| "can i get a regen?" in party chat | On a test server |
| Squads: Call, Dismiss, Recall all, order, attack my target, jobs | On a test server |
| Tactician hands lines to GambitsRevamped and takes them out again | On a test server. A call-out was seen in the game with an earlier version |
| Wayfarers: filling an alliance, also from other areas | On a test server |
| All add-ons loaded together | On a test server in parts, and offline side by side |

A test server here means the real game server of XI Forever with mates and monsters, but without the game's window.

## Not tested, or not seen in the game

- **Nothing of this version was played in the game yet.** How the windows look and feel, and how smooth it is, nobody has seen.
- **XI Forever v0.5.7: not yet tried on a v0.5.7 server.** I compared the files TantaSuite touches in both versions and fitted what had changed. The offline tests that play with XI Forever's own files pass on both versions.
- Sneak Attack and Trick Attack at a camp: offline only.
- A Bard with GambitsRevamped in a camp fight: offline only.
- Tactician with a real Ollama on your PC.
- Not every job was played. Classic mates and Trusts are not taken.

## Known faults

- GambitsRevamped's tab is still called "Gambits" in the window. It is mine. XI Forever's own add-on has the same name.
- A mate who slept at a camp may be moved by a gambit about ten seconds late after waking.
- Tactician with Ollama: an accent you type in the game arrives there as a question mark.
- If XI Forever refuses a mate's new support job and also the way back, the new main job stays. The list shows what the mate has.
- A PNPC that has just left another party can refuse to join yours.
- On a very small radar with nearly all extras on, lines can lie over each other.
- AP XI Radar has no zone maps and no map squares such as (H-9) in this alpha. Their numbers came from AP Radar and its players, and I am asking for permission first. The map around you, hunting, timers and alerts are all there.
- Close the game and the launcher yourself before the setup. It checks that, but in a rare case Windows tells it nothing.

## Still being worked on

- The name GambitsRevamped everywhere in the game.
- A cleaner window: tabs that join the page.
- An icon theme, and a Gear list without levels.
- Asking a mate for something from a window instead of typing.
- Planned for after this alpha: more of what XI Forever's own menus do for your squad, inside the add-ons, quicker to load and easier to read. Which parts come first is not decided yet.

## What is in it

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
- **[Gambits Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) 0.2.19:** tell each mate what to do and when, one line at a time, for spells, songs, abilities, weapon skills, medicine and places to stand. Every line has its own switch, and OFF means never. The **Gear** tab wears sets for you. Gear changes numbers only, never the look.
- **[Squads Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) 0.1.4a:** call, dismiss and recall your mates, saved squads, a profile for each mate, Attack my target and Stop, bot players into your squad, and job changes.
- **[Camp Revamped](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) 0.1.9:** pick a spot. Your mates hold it, pull what you ticked, fight there, and rest between fights.
- **[Wayfarers](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) 0.1.8 (preview):** find the PNPCs of your world, let them join you, fill a party or an alliance, and give orders and waymarks.
- **[AP XI Radar](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) 0.1.10:** a map of what is around you, a hunt list with respawn times, alerts, and a radar over the game.
- **[Tactician](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) 0.2.15 (TantaTac in the setup):** what a monster is weak to, lines for GambitsRevamped to match, skillchains, camps for your level, and mates who answer in party chat.

## New and changed since the test build 0.1.7-alpha1

This is the first public version. This part is for the few who had the test build.

**New**
- Ask for a spell in party chat, also while my add-ons play your mates. "haste all" waits for the spell to be ready again and reaches everybody. A mate who has fallen or sleeps is passed over for one who can.
- Squads: **Attack my target**, **Stop**, the order of **Call all**, **Add a bot player**, **Change job**.
- What TantaSuite switched off comes back when you unload my add-on, in safe mode, and when TantaSuite ends. What you had switched off yourself stays off.
- An add-on can leave the levels out of the squad bar. They stand in the tooltip then.
- Camp takes several kinds of monster to pull, and shows your mates as portraits.
- Wayfarers: **Fill my alliance** also asks PNPCs in other areas, and asks what you want them for.
- Radar: larger words over the game. It stays behind open windows.
- Tactician: people around you can answer in /say, off at first.

- For XI Forever v0.5.0 and v0.5.7. On v0.5.7 calling a mate and coming back after a fall share one timer, and TantaSuite follows it.
- Wayfarers on v0.5.7: **Stop attack** calls the pet back too, and PNPCs in a Ballista match are not asked.

**Changed**
- AP XI Radar comes without zone maps and map squares, until I have permission for their numbers.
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
- At a camp, a mate whose gambit put the mate far from the monster was pulled back after 20 seconds and went to and fro, with the weapon away and out again. Now the mate stays there. Tested on a test server.
- What TantaSuite switched off, such as XI Forever's own Gambits, could stay off when the game ended in the moment it was coming back. Now it is written down until it is really there.
- With everything unloaded and the window shut for two minutes, `/suite load` put TantaSuite into safe mode. Now it loads.
- With Classic mates, XI Forever's own Dismiss could be held back. Now it always works.
- Squads: when a mate's new support job was refused, the main job stayed changed. Now both go back.
- AP XI Radar: the badge stays inside the radar at every screen size, and long names stay inside their box.
- Tactician: an answer of Ollama with an accent or a curved quote is used now. An accent you type yourself in the game still reaches Ollama as a question mark.
- After **Recall all**, the tab of GambitsRevamped no longer says for a moment that there are no gambits for a mate's job.
- XI Forever's squad chat could stay off after Tactician was unloaded. It comes back by itself at the next load.
- **Back to how it was before TantaSuite** with one damaged saved copy stopped and left Rollback shut. Now every copy is looked at first; if one is damaged, nothing is changed and Rollback still works.
- A healer who walked round a wall to see somebody could walk about a second too long.
- AP XI Radar: the map can be dragged and follows you also where no zone map is there.

## New and changed since the test build 0.1.7-alpha1

This is the first public version. This part is for the few who had the test build.

**New**
- Ask for a spell in party chat, also while my add-ons play your mates. "haste all" waits for the spell to be ready again and reaches everybody. A mate who has fallen or sleeps is passed over for one who can.
- Squads: **Attack my target**, **Stop**, the order of **Call all**, **Add a bot player**, **Change job**.
- What TantaSuite switched off comes back when you unload my add-on, in safe mode, and when TantaSuite ends. What you had switched off yourself stays off.
- An add-on can leave the levels out of the squad bar. They stand in the tooltip then.
- Camp takes several kinds of monster to pull, and shows your mates as portraits.
- Wayfarers: **Fill my alliance** also asks PNPCs in other areas, and asks what you want them for.
- Radar: larger words over the game. It stays behind open windows.
- Tactician: people around you can answer in /say, off at first.

- For XI Forever v0.5.0 and v0.5.7. On v0.5.7 calling a mate and coming back after a fall share one timer, and TantaSuite follows it.
- Wayfarers on v0.5.7: **Stop attack** calls the pet back too, and PNPCs in a Ballista match are not asked.

**Changed**
- AP XI Radar comes without zone maps and map squares, until I have permission for their numbers.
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
- At a camp, a mate whose gambit put the mate far from the monster was pulled back after 20 seconds and went to and fro, with the weapon away and out again. Now the mate stays there. Tested on a test server.
- What TantaSuite switched off, such as XI Forever's own Gambits, could stay off when the game ended in the moment it was coming back. Now it is written down until it is really there.
- With everything unloaded and the window shut for two minutes, `/suite load` put TantaSuite into safe mode. Now it loads.
- With Classic mates, XI Forever's own Dismiss could be held back. Now it always works.
- Squads: when a mate's new support job was refused, the main job stayed changed. Now both go back.
- AP XI Radar: the badge stays inside the radar at every screen size, and long names stay inside their box.
- Tactician: an answer of Ollama with an accent or a curved quote is used now. An accent you type yourself in the game still reaches Ollama as a question mark.
- After **Recall all**, the tab of GambitsRevamped no longer says for a moment that there are no gambits for a mate's job.
- XI Forever's squad chat could stay off after Tactician was unloaded. It comes back by itself at the next load.
- **Back to how it was before TantaSuite** with one damaged saved copy stopped and left Rollback shut. Now every copy is looked at first; if one is damaged, nothing is changed and Rollback still works.
- A healer who walked round a wall to see somebody could walk about a second too long.
- AP XI Radar: the map can be dragged and follows you also where no zone map is there.

## If you move from v0.5.0 to v0.5.7

1. **Back up your game first, above all its database.** XI Forever's update changes the database. My Rollback takes back only what TantaSuite changed, not XI Forever's update.
2. Let XI Forever update. The game and the server have to be the same version.
3. Run the TantaSuite setup once and press **Repair**. The tick in the launcher can be gone after an update; Repair sets it again.

What is different on v0.5.7, with or without TantaSuite: all your mates are New ones, a call and a fall have one timer together, and a fallen mate comes back by itself when the time is up.

## Install and the way back

Install, Rollback and "Back to how it was before TantaSuite": the page Install of the wiki. If something goes wrong in the game, type `/suite safe`: your mates go back to XI Forever.
