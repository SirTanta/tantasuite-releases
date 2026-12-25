# AP XI Radar: Keys and commands

[AP XI Radar](AP-XI-Radar)

## The keys

XI Radar binds its keys through Ashita. A key never works while the chat line is open or while you type in a text box. A key that something else already holds is left alone and told in chat, never taken.

The names below are the ones you see in **Settings > Keys**. In TantaSuite four of them have their own wording, and there is no key for locking windows there, because the windows belong to the box.

| What it does | Alone | In TantaSuite | Key at first |
|---|---|---|---|
| Open the map | Radar window | Radar tab: the map | M |
| Open the map (second key) | Radar window (second key) | Radar tab: the map (second key) | Ctrl+Alt+M |
| Open the Hunt list | Hunt window | Radar tab: Hunt | Ctrl+Alt+H |
| Radar over the game on or off | Overlay on / off | Overlay on / off | Ctrl+Alt+O |
| Move the radar over the game | Move the overlay | Move the overlay | Ctrl+Alt+L |
| Lock the windows | Lock the windows | (none) | Ctrl+Alt+Shift+L |
| Mark or unmark your target | Mark / unmark my target | Mark / unmark my target | Ctrl+Alt+T |
| Open Settings | Settings window | Radar tab: Settings | Ctrl+Alt+U |
| Put the radar over the game back | Reset the overlay | Reset the overlay | Ctrl+Alt+K |

Change a key on **Settings > Keys**: click its row, type the key in the field and press **Apply**. The form is Ashita's own: `^` is Ctrl, `!` is Alt, `+` is Shift, then the key, so `^!M` is Ctrl+Alt+M. Empty means no key. "Ctrl+Alt+M" is understood too. Next to each row you read its state:

- **on**: the key is bound.
- **no key**: the row has no key.
- **taken by something else**: another add-on or a `/bind` holds it. A **Take it** button appears; press it if the key is only an old bind of XI Radar left behind. XI Radar looks again for a few seconds after it starts, because a second XI Radar needs about a second to let go.
- **could not bind**, **not a key**: the text could not be used.

A plain game key such as W, A, S, D, Tab, Enter, Escape, Space or a digit gets the note "alone is a game key; add Ctrl or Alt". **Default keys** puts all of them back.

## On the map

These work while the map has the focus and you are not typing.

| Key or mouse | What it does |
|---|---|
| Home, Space, or a double click | In TantaSuite: back to what is near you. Alone: the map goes with you again (Follow) |
| F | The map goes with you, or stays where it is |
| + (or =) and - | Closer, further. Alone this needs a map picture |
| 0 | Needs a map picture. In TantaSuite the whole zone; alone, back to the first zoom |
| Mouse wheel | Closer, further |
| Drag | Look around |
| Right click | The menu of the spot, monster or marker under the mouse |

## The command `/xiradar`

`/xiradar help` prints this list in chat.

| Command | What it does |
|---|---|
| `/xiradar radar`, `hunt`, `settings` | Open or close that window. In TantaSuite: open the Radar tab on that screen (`radar` is the map). |
| `/xiradar overlay [on\|off]` | The radar over the game |
| `/xiradar move` | Move mode: drag the radar, its corner changes the size, the wheel the range |
| `/xiradar range <yalms>` | Range of the radar over the game (10 to 300) |
| `/xiradar size <px>` | Size of the radar over the game (160 to 2000) |
| `/xiradar pos <x> <y>` or `pos center` | Where the radar over the game stands on the screen, or back on your character |
| `/xiradar rotate [on\|off]` | The radar turns with the way you face |
| `/xiradar map [on\|off]` | The zone map under the radar over the game |
| `/xiradar map pack [name]` | Without a name, lists the map packs. With one, uses that pack for all zones. |
| `/xiradar mark` | Mark or unmark your target |
| `/xiradar lock` | Lock or unlock the windows (alone only) |
| `/xiradar reset` | The radar over the game back to the middle of the screen, at its first size and range |
| `/xiradar reload data` | Read the data files and the map folders again |

Where a command takes `on` or `off` and you give neither, it switches.
