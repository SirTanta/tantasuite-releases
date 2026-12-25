# Wayfarers (preview)

**Meet the other adventurers of your world, and ask them along.** Version 0.1.7 in TantaSuite 0.1.7.

## Where it comes from

The player NPCs, with their lives, their parties and their talk, are the work of the **XI Forever Offline** team. Wayfarers is only a door to them: a party finder, asking them along, and filling an alliance. Without that team there would be nobody to meet.

Parts of its code come from theirs, and I changed them: from XI Forever Offline's alliance, invitation and camp code, from its party orders, and from the way its own windows talk to the server. The way settings are written to a file comes from **GambitsV2** by **[wildcabbagepatch](https://github.com/wildcabbagepatch)**. XI Forever's server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. **Ashita**, by atom0s and the Ashita team, runs the add-ons. The code I took is GPL-3.0, and so is Wayfarers. Thank you to all of them.

The tab, the search, the gathering and the changes are mine, and so are the faults in them. The XI Forever team did not make Wayfarers and does not support it: please bring problems with it to me, not to them.

The full list: [licence and credits](https://github.com/SirTanta/tantasuite-releases/blob/main/LICENSE-AND-CREDITS.md).

Your world has PNPCs: player-like characters with white names and lives of their own. Wayfarers helps you find them and ask them to join you. They can say no, and they tell you why. When you part, they go back to what they were doing.

> **This is a preview.** This version was tested outside the game only. It was tested with automatic tests on a PC, and on a test server with PNPCs from your own area. PNPCs who come from other areas were tested on a PC only. TO CONFIRM after the last server run. Alliances with PNPCs have never been tried in the game.

![A drawing with made-up people, not a screenshot: only the White Mages within five levels of you.](media/wayfarers-finder.gif)

*A drawing with made-up people, not a screenshot: only the White Mages within five levels of you.*

## First steps

1. Load **Wayfarers** in the TantaSuite window, or type `/wayfarers` once it is loaded.
2. Open **Party Finder**. Look for a job, a level or a name.
3. Open **Forming Parties**, pick the roles you need and switch it on. PNPCs who fit come by themselves. There is no Invite button in Wayfarers, on purpose. The game's own party menu works too, for a PNPC near you.
4. On the page **Party**, press a name for the orders: **Follow**, **Stay**, **Attack**, **Stop attack**.

## What it does

- **Party Finder** and **Everywhere:** see who is near you, or who is online in every area. The Party Finder puts the PNPCs nearest to your level first. The role of a PNPC is that of its main job.
- **Orders** and **waymarks** for the PNPCs with you. Up to 30 saved sets of marks.
- **How a PNPC fights:** role, healing, buffs, weapon skills and where to stand, on the page of that PNPC.
- **Alliance:** ask a whole PNPC party into your alliance, and let them go again. **Fill my alliance** asks PNPCs one by one, up to 18 with you.
- **Join a Party:** ask to join a PNPC party at its camp. This means leaving your own party first.
- **Full party in small fights:** takes six into a battlefield made for fewer. Off until you press it. It makes these fights much easier.

## Good to know

- Your own squad mates are not PNPCs. Wayfarers leaves them alone.
- After you unload Wayfarers, a part of it can keep running for about **two minutes**.
- Unloading takes back your orders and waymarks and lets the PNPC parties in your alliance go. PNPCs in your own party stay in it.
- PNPC parties wait until the treasure pool is empty before they leave.
- With more than 12 PNPCs some may stand still.
- PNPCs cannot stay with you in Dynamis.
- Marks shown in the game world may stand in the wrong place. This was never checked in the game.
- If the tab says **Wayfarers is installed twice**, run the Uninstall of the separate Wayfarers and restart the game server.

## More

This page is a summary. Every button and setting is explained on the pages of the add-on itself:

- [The Wayfarers wiki](https://github.com/SirTanta/wayfarers-releases/wiki) (not public yet)
- [Wayfarers, releases](https://github.com/SirTanta/wayfarers-releases) (not public yet)
