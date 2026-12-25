# Tactician (TantaTac)

**Knows what you are fighting and builds the gambits for it.** Version 0.2.12 in TantaSuite 0.1.7. In the setup it is called TantaTac, in the game its tab is called Tactician.

## Where it comes from

Tactician reads the files of the **XI Forever Offline** server, which stands on Phoenix and LandSandBoat: monsters, weapon skills, skillchains, spells, camps, missions and quests. How it reads a line in party chat is partly code and word lists from theirs, changed by me, and several of its rules follow theirs. The camps go back to levelling guides that players wrote. Its lines run in **GambitsRevamped**, which started from XI Forever's Gambits. How the lines are chosen, the pages and the written answers are mine.

The full list: [licence and credits](https://github.com/SirTanta/tantasuite-releases/blob/main/LICENSE-AND-CREDITS.md).

> Play in the game has only begun. With an earlier version, a skillchain call-out and mates who speak up were seen. Reading monsters and handing lines to GambitsRevamped ran on a test server with version 0.2.1. The rest was tried offline only.

![A drawing with a made-up fight, not a screenshot: lines go into GambitsRevamped and come out again.](media/tactician-lines.gif)

*A drawing with a made-up fight, not a screenshot: lines go into GambitsRevamped and come out again.*

## First steps

1. Load **GambitsRevamped** (**Gambits** in the TantaSuite window) and **Tactician**, and activate your mates in GambitsRevamped.
2. Target a monster. The tab shows what it is weak to and what it resists.
3. Leave **Mode** on **Suggest**. When lines are offered, press **Use these** to put them in for this fight.

| Mode | What it does |
|---|---|
| Off | Reads nothing and changes nothing |
| Suggest | Shows lines and waits for you. This is the start value |
| Automatic | Puts lines in at the start of a fight and takes them out after it |

It never changes a line of your own. It never moves, targets or fights with your own character.

## What it does

- **For this fight:** each line has its reason. **Take them out** removes them, **Not now** puts them away until the next monster.
- **Skillchains:** the best chain your mates can make, before a fight too.
- **You and your party:** how well each of you does against a monster.
- **Where to go next:** camps for your level, your missions and your open quests.
- **Call-outs:** a line in your own chat log. Off at first. Only you see it.
- **Talk:** your mates answer your party lines. Off after every login. People around you can answer in /say too, off at first. See [Chat services and your key](Chat-services-and-your-key).
- **Conversations:** the chat your game receives, in one list. Off at first, kept in memory only.

## Good to know

- Lines need GambitsRevamped 0.2.5 or newer. TantaSuite 0.1.7 has 0.2.16. Without GambitsRevamped you get advice only, and the tab says so.
- Only **New** mates get lines and Talk answers.
- Rolls get no line and no tip. Food, medicine and where to stand are tips in words.
- Samurai and Thief get the best chain as a tip or a call-out, not as a line.
- What does the most is worked out from the server's files. It was not measured in a fight.
- A line of your own that would waste a spell is only named. It is not skipped.

## More

This page is a summary. Every button and setting is explained on the pages of the add-on itself:

- [The Tactician wiki](https://github.com/SirTanta/tantatac-releases/wiki) (not public yet)
- [Tactician, releases](https://github.com/SirTanta/tantatac-releases) (not public yet)
