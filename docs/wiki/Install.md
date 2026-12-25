# Install

**The download is not public yet.** Updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

![A drawing of the setup window, not a screenshot: two more add-ons are switched ON and installed. Nothing was installed for it.](media/setup-install.gif)

*A drawing of the setup window, not a screenshot: two more add-ons are switched ON and installed. Nothing was installed for it.*

 These steps are for the setup of version 0.1.7 (alpha).

## What you need

- **XI Forever Offline v0.5.0**, both the game and the server, on Windows. On any other version Install and Repair stay switched off.
- The whole TantaSuite ZIP, unpacked.
- New squad mates, for the add-ons that play mates.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher. The setup names what still runs and waits for it.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest. Any other place works too.
3. Start **TantaSuite Setup.bat**.
4. Look at the top of the window. It should say `XI Forever v0.5.0 found`. If it shows no folder or the wrong one, press **Other folder...** and choose the folder that holds `XI Forever Offline.exe`.
5. On a first install all six add-ons stand on **ON**. Switch the ones you do not want to **OFF** and press **Install selected**. Read what it says and confirm.
6. Wait for **Done**. You can then press **Launch XI Forever** in the same window, or start the launcher yourself.
7. In the launcher open **OPTIONS**, **Addons**. Press **Refresh** if the launcher was open. Check that **TantaSuite_Core** and the add-ons you want are ticked. If you had unticked TantaSuite before an upgrade, the new entries stay unticked until you tick them.
8. Start the game. Press the small **TantaSuite** button, or type `/suite`.

**Keep the unpacked folder.** The Rollback button is in its setup.

If the power goes off in the middle of an install, start the setup again and do what it says. An install that was cut off can be started again: it puts everything back first and then installs. This was tested on folders made for the test, not on a real game.

## In the game

- A tick in the launcher asks TantaSuite to load that add-on when the game starts.
- To load or unload one yourself, open **+ Add-ons** in the window (it can show as a plain **+**) and press **Load** or **Unload**.
- An add-on that is loaded still waits for you. In GambitsRevamped you press Activate, in Camp you set a camp, and so on.

| Command | What it does |
|---|---|
| `/suite` | Opens or closes the window |
| `/suite load gambits` | Loads one add-on. `unload` takes it off again |
| `/suite safe` | Unloads every add-on and keeps your list |
| `/suite safe off` | Loads your list again |
| `/suite lock`, `/suite unlock` | Locks the window in front, unlocks all |
| `/suite reset` | Puts the button and the windows back where they started |

## Update

1. Close the game and the launcher.
2. Unpack the newer ZIP and start its **TantaSuite Setup.bat**.
3. Keep the add-ons you want on **ON** and press **Install selected**. An add-on you switch to OFF is removed.

Your settings and your ticks in the launcher stay.

## If you have a separate, older version

- **Gambits Revamped:** if it still starts with the server, switch it off first. Open **Older add-ons** in the setup and press **Switch it off...**. It shows first what it does. Your lists are copied, and the old ones stay where they are.
- While GambitsRevamped is installed, the setup takes XI Forever's own Gambits out of the launcher's start list. Rollback and Remove put it back.
- **Do not delete** `Ashita\config\addons\GambitsRevamped`. Your GambitsRevamped lists are in it.
- **Do not use** the older version's `Restore XI Forever.bat` to get rid of it. It can take XI Forever and your characters back to an older day.
- **Wayfarers:** run its own Uninstall before you install the one in TantaSuite. Unticking it leaves its server changes in place.
- **XI Radar:** use the separate program or the Radar in TantaSuite, not both together. See [AP XI Radar](AP-XI-Radar).

## Do not update the game on top

Update and Repair in the XI Forever launcher move the game to the newest XI Forever version. TantaSuite 0.1.7 installs and repairs on v0.5.0 only. If you want to update XI Forever, take TantaSuite out first: [Rollback and remove](Rollback-and-remove).
