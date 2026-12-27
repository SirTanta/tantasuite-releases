# Rollback and remove

My goal is that you rarely need this page. There are three ways back, from quick to complete, and **Remove everything** for when the setup refuses one of them.

**When the setup says no.** The setup refuses a way back, and changes nothing, when

- XI Forever was updated since, and the way back would leave an older TantaSuite or an older, separate add-on in the game that does not know the new version,
- a saved copy it needs is damaged, or somebody else changed a file since and it cannot be put back safely.

Then use **Remove everything**. It takes TantaSuite out, and an older, separate add-on stays switched off. No button here takes back an update of XI Forever itself, or what that update did to your database.

![A drawing of the setup window, not a screenshot: Rollback takes back the last change, the button below takes back everything.](media/setup-rollback.gif)

*A drawing of the setup window, not a screenshot: Rollback takes back the last change, the button below takes back everything.*

| You want | Use |
|---|---|
| Your mates back right now, in the game | `/suite safe` |
| To take back the last change of the setup | **Rollback** |
| Everything as it was before TantaSuite | **Back to how it was before TantaSuite** |
| TantaSuite out, whatever happened since | **Remove everything** |

## 1. In the game: /suite safe

1. Type `/suite safe` in the chat.
2. Every add-on is unloaded and your mates go back to XI Forever. Your list of add-ons is kept. XI Forever's own Gambits, and any other add-on TantaSuite had switched off, is given back. This last part was tested outside the game only.
3. To load your list again, type `/suite safe off`, or press **Load my list** on the **+ Add-ons** page.

A part of Wayfarers can keep running for about two minutes after you unload it.

## 2. In the setup: Rollback

Rollback takes back the last change of the setup: the files and start lines that change touched.

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Start **TantaSuite Setup.bat** from the folder you unpacked.
3. Open **More actions** at the bottom left and choose **Rollback**.
4. Read what it will take back and confirm.

The setup says how many changes Rollback can still take back, or that it is not possible now and why.

## 3. In the setup: Back to how it was before TantaSuite

This takes back all changes at once, after one yes.

1. Close the game and the launcher.
2. Start **TantaSuite Setup.bat**.
3. Press **Back to how it was before TantaSuite**. The button is on the page below the list of add-ons. It shows only when there is something to take back.
4. Read the text and confirm.

An older add-on that the setup switched off is switched on again, if you still have it and your XI Forever is still v0.5.0.

If this is cut off, for example by a power cut, start the setup again. It says which button continues. Keep the folder `tantasuite-installed` in your game folder until it is done: the recovery copies are in it.

## If an install was cut off

For example by a power cut, or because the setup was closed by force. Start the setup again and press **Install selected**, **Remove** or **Rollback**. It first puts back what was half done, whatever version you are on, and then goes on. If an older TantaSuite is back after that and does not know your XI Forever, the setup says so: do not play with it, press **Install selected** again.

## What happens to your settings and lists

- Settings and lists you made since the install are not lost. They stay, or go into the folder `tantasuite-installed\kept`. The setup says which.
- Your settings are in `Ashita\config\addons\TantaSuite`.
- Your older GambitsRevamped lists in `Ashita\config\addons\GambitsRevamped` are not deleted by any button of the setup.

## Remove one add-on

1. Close the game and the launcher and start the setup.
2. Switch that add-on to **OFF** and press **Install selected**.

## Remove everything

1. Close the game and the launcher and start the setup.
2. Open **More actions** and choose **Remove**.

Your saved settings stay, unless you first tick the box on the page that says Remove takes your saved settings in TantaSuite too.

Remove is not the same as going back. It takes TantaSuite out, and it does not switch every older add-on on again. To reverse what the setup did, use **Back to how it was before TantaSuite**, as long as the setup allows it.

## If you already updated XI Forever

- **You are on v0.5.7:** Install, Repair and Check work. If you had an older TantaSuite before the update, install 0.1.8e over it. Rollback to the older one is refused then, because it does not know v0.5.7.
- **You are on another version:** the setup says **Recovery only**. Install and Repair are off. **Remove everything** works, and the ways back work unless they would leave something in the game that does not know your version.
