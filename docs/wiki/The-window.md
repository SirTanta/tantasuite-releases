# The window

One small **TantaSuite** button opens one window. Each add-on you load is a tab in it. Type `/suite` to open or close it.

> I have used an earlier test build of TantaSuite (0.1.7-alpha1) in my own game. This version was tested outside the game only. What I have checked is on the page [Verification](Verification).

## When add-ons share a job

Some add-ons do the same job as one you may already have, for example GambitsRevamped and XI Forever's own Gambits. Both cannot run together. When you load mine, TantaSuite switches the other one off and says so.

**TO CONFIRM (built and tested offline, not yet tried in the game):** what TantaSuite switched off is given back when you unload my add-on, in safe mode, and when TantaSuite itself ends. This counts for XI Forever's own Gambits, its squad panel, and older separate versions of my add-ons. What you had switched off yourself stays off.

It takes about ten seconds. If one does not come back, TantaSuite says so in chat and names the line to type, for example `/addon load Gambits`.

## Ask for a spell in party chat

Type what you need in party chat, for example "can i get a regen?". The mate who can cast it does so, or says why not. This works while my add-ons play your mates too. **TO CONFIRM after the server test.**

## Every feature and control

The last column says if it was tried in the game. This version was tested outside the game only. "An earlier version" means that I saw it work in an older build.

### The setup

![A drawing of the setup window, not a screenshot: two more add-ons are switched ON and installed. Nothing was installed for it.](media/setup-install.gif)

*A drawing of the setup window, not a screenshot: two more add-ons are switched ON and installed. Nothing was installed for it.*

| Control | What it does | Tried in the game |
|---|---|---|
| **Other folder...** | Choose the game folder yourself when the setup did not find it. | Not this version |
| **ON / OFF** | One switch for each add-on. What you switch OFF is removed at the next install. | Not this version |
| **Descriptions** | Shows or hides one line about each add-on. | Not this version |
| **Older add-ons** | Lists separate, older versions, with **Switch it off...** and **Switch it on again...**. | Not this version |
| **What to do** | Says which programs still run and how to end them. | Not this version |
| **Install selected** | Installs, updates or removes until the game matches your switches. | Not this version |
| **Launch XI Forever** | Opens the launcher after a good check. It never updates or repairs the game. | Not this version |

### The way back in the setup

![A drawing of the setup window, not a screenshot: Rollback takes back the last change, the button below takes back everything.](media/setup-rollback.gif)

*A drawing of the setup window, not a screenshot: Rollback takes back the last change, the button below takes back everything.*

| Control | What it does | Tried in the game |
|---|---|---|
| **More actions, Repair** | Puts my own files back when one was changed or is missing. | Not this version |
| **More actions, Check** | Says how things are. Changes nothing. | Not this version |
| **More actions, Rollback** | Takes back the last change. | Not this version |
| **More actions, Remove** | Takes TantaSuite out. Your settings stay unless you tick the box about them. | Not this version |
| **Back to how it was before TantaSuite** | Takes back all changes at once, after one yes. | Not this version |

### The window and its tabs

![A drawing with made-up mates, not a screenshot: the button, the tabs, and Camp popped out and put back.](media/window-tabs.gif)

*A drawing with made-up mates, not a screenshot: the button, the tabs, and Camp popped out and put back.*

| Control | What it does | Tried in the game |
|---|---|---|
| **The TantaSuite button** | Opens and closes the window. Drag it where you like. | An earlier version |
| **Tabs** | One for each add-on you loaded. Each tab keeps its own size. | An earlier version |
| **Pop out / Put it back** | Gives a tab a window of its own, and takes it back. | Not this version |
| **Padlock** | Keeps a window where it is. `/suite lock` and `/suite unlock` do the same. | Not this version |
| **The squad bar** | A portrait for each mate with job and level. The chosen one has a gold edge. | Not this version |

### The Add-ons page

![A drawing, not a screenshot: Squads is loaded, then Safe mode unloads everything and Load my list brings it back.](media/window-addons.gif)

*A drawing, not a screenshot: Squads is loaded, then Safe mode unloads everything and Load my list brings it back.*

| Control | What it does | Tried in the game |
|---|---|---|
| **Load / Unload** | Starts or stops one add-on. After Load its tab opens by itself. When you unload one, your mates go back to XI Forever. | An earlier version |
| **Take it off** | Takes an add-on off your list. | Not this version |
| **Safe mode** | Unloads everything and keeps your list. `/suite safe` does the same. | Not this version |
| **Load my list** | Ends safe mode and loads your list again. | Not this version |
| **The other add-on comes back** | What TantaSuite switched off for an add-on is switched on again after you unload it, in safe mode and at the end. | Not this version. TO CONFIRM in the game |
| **The guard** | After two sessions in a row that end within ten minutes of an add-on starting, that add-on is not started by itself. | Not this version |

### Settings of the window

![A drawing, not a screenshot: two themes, then larger and smaller text.](media/window-settings.gif)

*A drawing, not a screenshot: two themes, then larger and smaller text.*

| Control | What it does | Tried in the game |
|---|---|---|
| **Theme** | Picks the colours. Eight come with it. | Not this version |
| **Import theme** | Adds a theme file of your own. | Not this version |
| **Size** | Smaller or larger text and controls, 70 to 200 percent. | Not this version |
| **Spacing** | How much room stands between rows. | Not this version |
| **See-through** | How much of the world shows through the window. | Not this version |
| **Tab names** | When the tabs show their names. | Not this version |
| **The game's own font** | Uses the font the game has instead of the one of a theme. | Not this version |
| **Reduce motion** | Nothing fades, rolls or glides. | Not this version |
| **Usual size on every tab** | Undoes the sizes you dragged. It shows only after you dragged one. | Not this version |

### Asking for a spell in party chat

![Drawn by hand, not a picture from the game: Mira says that Regen is coming and casts it.](media/chat-ask-a-spell.gif)

*Drawn by hand, not a picture from the game: Mira says that Regen is coming and casts it.*

| Control | What it does | Tried in the game |
|---|---|---|
| **"can i get a regen?"** | The mate who can cast it does so, also while GambitsRevamped or another add-on plays that mate. | Not this version. TO CONFIRM after the server test |
| **"mira haste me"** | Begin with a name to ask that one mate. | Not this version. TO CONFIRM after the server test |
| **Off stays off** | A spell you switched OFF for a mate in GambitsRevamped is not cast by that mate, also when you ask for it. Another mate does it, or you are told that it is switched off. | Not this version. TO CONFIRM after the server test |
| **Why not** | If nobody can just now, the mate says why: not enough MP, not ready yet, too far away, silenced. | Not this version. TO CONFIRM after the server test |
