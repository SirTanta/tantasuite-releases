# Chat services and your key

**TO CONFIRM before publishing: this page describes Tactician 0.2.10. Check it against the final build.**

## The short answer

- **There is no key to enter at present.** No add-on of TantaSuite has a field for one.
- **No online chat service can be connected yet.** There is nothing to sign up for and nothing to pay.
- **Nothing leaves your PC.**
- If you already run Ollama on your own PC, the people around you can use it. That is off at first.

## Talk: your mates

Talk is a page inside [Tactician](Tactician). Your New squad mates answer your own party lines with **written lines**, filled with real numbers from the game. No language model makes them, and Talk remembers nothing about your chats.

| You ask | A mate answers with |
|---|---|
| "HP?", "MP?", "TP?" | The real numbers at that moment |
| "buffs?" | Buffs and bad effects, by name |
| "what are you doing?" | Fighting, casting, resting, or nothing |
| "what is it weak to?" | What the Tactician read about the monster |

1. Load **Tactician** and open **More**, then **Talk**.
2. Press the **Talk** row to ON. This switches XI Forever's own squad chat off, so that only one of them answers.
3. Ask in party chat, for example "MP?". One mate answers. Begin with a mate's name to ask that mate, or with "everyone" to hear them all.

Talk is off again after every login.

![A drawing with a made-up squad, not a screenshot: one mate answers "MP?", and "everyone MP?" asks them all.](media/tactician-talk.gif)

*A drawing with a made-up squad, not a screenshot: one mate answers "MP?", and "everyone MP?" asks them all.*

## Talk: people around you

Off at first. Not tried in the game yet.

1. On the **Talk** page press **People around you answer** to ON.
2. Target an NPC, an adventurer who rests in town, or a bot player, at most 12 yalms away.
3. Type a line in /say, such as "hi", "who are you?" or "what time is it?".

That one answers, and only you see it. Quests, trades and invites stay the game's own.

![A drawing with a made-up townsperson, not a screenshot: say hi, and that one answers.](media/tactician-people.gif)

*A drawing with a made-up townsperson, not a screenshot: say hi, and that one answers.*

### Ollama on this PC

**When no written line fits** has two choices: **Written lines**, or **Ollama on this PC**.

- It needs [Ollama](https://ollama.com) running on your PC, with a model that is **loaded already**. TantaSuite never downloads, loads or unloads one.
- Answers with numbers, strange names or promises are thrown away, and the written line is said. A model can still be wrong.
- It was tried against a pretend Ollama only. How good and how fast real answers are is not known.

## Get XI Forever's squad chat back

Talk gives it back by itself: when you switch Talk off, when you unload Tactician, in safe mode and when TantaSuite ends. After a crash or a logout with Talk on, it comes back at your next login with Tactician loaded. If you had squad chat off yourself, it stays off.

If it is still off, press **Turn squad chat on** on the Talk page, or type `!squad chat on`.

This is tested outside the game only.

## XI Forever's own chat helpers

"Squad mates talk" and "AI-written town and bot chatter" in the launcher belong to XI Forever, not to TantaSuite. Talk does not need them.

## Keep your keys safe

If you have a key for some online service, do not type it into the game chat, a TantaSuite settings file or a problem report. TantaSuite 0.1.7 never needs it. If a later version can use one, this page will say how. **TO CONFIRM:** nothing is decided here about how a key would be kept.
