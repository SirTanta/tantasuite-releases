# Known issues

TantaSuite 0.1.8 is an **alpha**. Please read this before you install. The steps I take before a release are on the page [Verification](Verification).

## What has been tried, and what has not

| Part | In the game | On a test server, no game window | Outside the game, offline |
|---|---|---|---|
| The box and the setup | An earlier version, 0.1.7-alpha1 | The box: yes. The setup needs none | Yes |
| GambitsRevamped 0.2.19 | An earlier version, 0.2.8 | Yes | Yes |
| Squads 0.1.4a | An earlier version | Yes | Yes |
| Camp 0.1.9 | An earlier version, 0.1.0 | Yes | Yes |
| Wayfarers 0.1.8 | An earlier version: the Party Finder. "Fill my alliance" was pressed and nobody joined | Yes | Yes |
| AP XI Radar 0.1.10 | An earlier version, 0.1.2 | It has no server part | Yes |
| Tactician 0.2.15 | An earlier version: a call-out and mates who speak up | Yes | Yes |

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 the server starts with TantaSuite in it, and that is all that has run there: no mate, no fight.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 nothing has run yet: I compared its files and ran the offline tests with them.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 nothing has run yet: I compared its files and ran the offline tests with them.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 nothing has run yet: I compared its files and ran the offline tests with them.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 nothing has run yet: I compared its files and ran the offline tests with them.

On a test server means the real server of XI Forever v0.5.0 with mates and monsters. On v0.5.7 nothing has run yet: I compared its files and ran the offline tests with them.

The versions in this release were tested outside the game only. "Offline" means with a stand-in for the game. It does not show how things look, feel or perform when you play.

This version has not been played in the game yet, so expect rough edges.

The setup was tried on made-up game folders and on copies of a real one. Not every job has been played.

## All add-ons

- Only for XI Forever Offline **v0.5.0** or **v0.5.7** (starts on a v0.5.7 server, not yet played there).
- Only **New** mates can be taken. Classic mates and Trusts are left alone.
- If two sessions in a row end within ten minutes of an add-on starting, TantaSuite does not start that add-on by itself the next time. Load it in the window to try again.

## Known limits by add-on

- **GambitsRevamped:** pull lines have not been tested. Nothing in the Gear tab was checked in the game.
- **Squads:** Before you change a mate's job: if you have not unlocked the mate's present job yourself, the mate cannot go back to it until you have. That is XI Forever's rule. The job keeps its level and gear. Changing all five mates with a preset takes five clicks. On a test server a mate sometimes stopped on the way while following after a recall. The cause is not known. If a mate walks oddly, switch **Move** off. When XI Forever refuses a new support job, the main job goes back too; if it refuses that as well, the new main job stays, and the list shows it.
- **Camp:** with Camp alone, healers cure in a fight only. A mate who slept at a camp may be moved by a gambit about ten seconds late after waking.
- **Wayfarers:** a part of it can keep running for about two minutes after you unload it. Beyond 12 PNPCs some may stand still. A PNPC that has just left another party can be refused by the game; the last line then says that one could not join. Not tested on a server: changing area, or logging out, while PNPCs are on their way to you from another area. World marks may stand in the wrong place.
- **AP XI Radar:** no zone maps and no map squares such as (H-9) in this alpha. I am asking the makers of those numbers for permission first. On a very small radar with nearly all extras on, single lines can lie over each other.
- **Tactician:** if you switch XI Forever's squad chat off yourself while Tactician is not loaded, the next load switches it on once. Switched off again, it stays off. Your mates answer with written lines only. No online service can be connected. Ollama on your own PC was tried against a pretend one only. With Ollama, an accent you type in the game arrives there as a question mark.
- **The setup:** close the game and the launcher yourself before you start it. It checks that, but in a rare case Windows tells it nothing, and then it takes the game for closed.
- **After you unload an add-on:** the add-on it replaced should come back by itself. That was tested outside the game only, see [The window](The-window).

## If something goes wrong

1. Type `/suite safe`. Your mates go back to XI Forever.
2. Look in `Ashita\config\addons\TantaSuite\errors.log`.
3. If that is not enough, use [Rollback and remove](Rollback-and-remove).

## Report a problem

Found a problem? [Open an issue](https://github.com/SirTanta/tantasuite-releases/issues). Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

Please do not send TantaSuite problems to the XI Forever team or to Square Enix.
