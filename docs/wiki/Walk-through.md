# Your first evening with TantaSuite

**Not released. A draft.** For XI Forever Offline **v0.5.0** and **v0.5.7** (starts on a v0.5.7 server, not yet played there). This page takes you from the download to one useful thing with each add-on, and back out again. Plan about half an hour. You can stop after any part.

**v0.5.7: do not update past it yet. v0.5.8 is not supported.**

> **This is an alpha.** Some of it is unfinished: [Known issues](Known-issues). That is why step 2 is a backup.

**The path:** 1 Download, 2 Back up, 3 Install, 4 Tick, 5 First look, 6 One add-on at a time, 7 The way back

## 1. Download and check

1. Take `TantaSuite-0.1.8.zip` from the [release page](https://github.com/SirTanta/tantasuite-releases/releases). All six add-ons are in it. You choose later which ones you want.
2. Check that the file arrived whole. Press the Windows key, type `powershell`, press Enter, and type this line with your own folder in it:

   `Get-FileHash "$env:USERPROFILE\Downloads\TantaSuite-0.1.8.zip"`

   The long number has to be the same as the SHA-256 on the release page. Capital or small letters do not matter. If it is another one, delete the file and download it again.
3. Unpack the **whole** ZIP into a folder of its own, for example `TantaSuite` on your desktop. Keep that folder: the way back is in it.

## 2. Back up your game

1. Open the XI Forever launcher. Go to **SYSTEM**, then **GM and testing**, and press **Back up database now**. You do not need a GM account for that button.
2. Look into the folder `backups` inside your XI Forever Offline folder. There is a new file with today's date.

### Which version of XI Forever

**Stay on the version you have.** TantaSuite 0.1.8 installs on v0.5.0 and on v0.5.7, and refuses every other one.

- **You are on v0.5.0:** stay there. TantaSuite was tested most on it. The Update button of XI Forever's launcher always takes the newest version, v0.5.8 at the moment, and not v0.5.7. **Do not unpack v0.5.7 over your game by hand:** the files would be new, but your database would stay the old one. Only the Update button converts it.
- **You are on v0.5.7:** do not press Update until I say that a newer version works.
- **You are on v0.5.8 or newer:** please wait for my next version. Do not copy older files over your game: its database would not fit them.
- **You start new and want v0.5.7:** XI Forever keeps its older releases. Take both packages of the release v0.5.7, `xi-forever-offline-v0.5.7-win64.zip` from [the launcher's releases](https://github.com/Hurami89/xi-forever-offline/releases) and `xi-forever-offline-server-v0.5.7-win64.zip` from [the server's releases](https://github.com/Hurami89/xi-forever-offline-server/releases). Unpack the first into a new, empty folder. Put what is inside the second one's folder into a folder named `server` in there, so that `server\xi_map.exe` exists. Then start `XI Forever Offline.exe`: its setup takes a server that is already there and does not download the newest one. Do not press Update afterwards. *I read this in their launcher's code. I have not tried it.*

If you update by accident, take TantaSuite out with **Remove everything** in its setup. If you ever had my older, separate Gambits Revamped or Wayfarers: after an update **Back to how it was before TantaSuite** is refused, because it would switch them on again, and they are made for v0.5.0.

## 3. Install

![A drawing of the setup window, not a screenshot.](media/setup-install.gif)

1. Close the game. Press **STOP** in the launcher, then close the launcher. Do this yourself every time.
2. In the unpacked folder start **TantaSuite Setup.bat**.
3. Look at the top line. It should say that XI Forever was found, with its version. If it names the wrong folder, press **Other folder...** and choose the one with `XI Forever Offline.exe`.
4. All six add-ons stand on **ON**. New to this? Leave **Gambits** and **Squads** on and switch the others **OFF** for now. You can add them any day by running the setup again.
5. Press **Install selected**, read what it says, confirm, and wait for **Done**.

If you had XI Forever's own Gambits in your start list: mine and theirs cannot run together, so the setup takes theirs out while mine is installed. Rollback puts it back.

## 4. Tick it in the launcher

1. Start the launcher. Open **OPTIONS**, then **Addons**.
2. **TantaSuite_Core** has to be ticked. Tick the add-ons you want beside it. If the launcher was open before, press **Refresh** first.
3. Start the game.

## 5. The first look in the game

![A drawing with made-up mates, not a screenshot.](media/window-tabs.gif)

1. Log in with your character and call your squad as you always do.
2. A small **TantaSuite** button is on the screen. Press it, or type `/suite`. The window opens, with one tab for each add-on.
3. Nothing happens to your mates yet. Every add-on waits until you tell it to begin.

**Remember this one line:** `/suite safe` lets go of everything at once, and XI Forever plays your mates again. `/suite safe off` brings it back.

## 6. One add-on at a time

Take one, get it to do one thing, then look at the next. This order works well:

### GambitsRevamped: one spell that a mate casts by your list

You need a White Mage among your squad mates, and an easy monster. A gambit is one line of a list: who, when, and what to do. The lists are ready, you write nothing today.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **Gambits**. No such tab? Open **+ Add-ons** and press **Load** beside GambitsRevamped.
   *A question stands on top: "Turn on the default gambits?" Press **Yes, choose the defaults**. Nothing starts yet.*
2. Call your squad as you always do.
   *Every mate has a small picture. Under it stands **Ready**: XI Forever still plays that mate.*
3. Press **Activate Gambits Revamped**.
   *At the bottom stands "Activating...". Then every picture says **Active**. This can take some seconds.*
4. Fight the easy monster, and let it hurt you a little.
   *When your HP is low enough for a line of the list, your White Mage cures you.*
5. Click the picture of your White Mage, then press **Status**.
   *"Last acted" names the line that did it, for example "Emergency Cure".*

That was your first gambit. Your own character is never moved, and nothing acts for you until you switch that on yourself.

![Ready, Activate, Active, and the line that acted](media/gambits-first-time.gif)

*A drawing with made-up mates, not a picture from the game.*

**No cure comes?** Does the picture say **Active**? Is there enough MP? **Status** also says why a line did not act.

**To stop it:** press **Deactivate Gambits Revamped**, or **Stop** for one mate. In a hurry, type `/suite safe`. XI Forever plays your mates again.

### Squads: call your squad, and send it home

You need at least one squad mate. None yet? Type `!squad new Bob WAR` in the chat. Stand in a town or in a quiet place.

1. Press the small **TantaSuite** button, or type `/suite`. The window opens. Choose the tab **Squads**. No such tab? Open **+ Add-ons** and press **Load** beside SquadsRevamped.
   *You see one row for each of your mates, with name, job and level.*
2. Press **Call all**.
   *The line under the buttons says who is on the way. If somebody stays home, it says why.*
3. Wait a few seconds.
   *Your mates stand beside you. Their rows show HP and MP, and their portraits stand in the bar above the list.*
4. Press **Dismiss all**.
   *Your mates go home. If you have to wait before the next call, the row says how long.*

That was it. Your mates walked and fought as XI Forever plays them, because you have not switched **Move** on for anybody.

![Calling the whole squad and sending it home](media/squads-first-time.gif)

*A drawing with made-up mates, not a picture from the game.*

**To stop it:** open **+ Add-ons** and press **Unload** beside SquadsRevamped. In a hurry, type `/suite safe`.

### Camp: one fight at a camp

You need two or more squad mates beside you. One of them has to be a fighter, such as a Warrior or a Paladin. Stand in a field with easy monsters, a little away from other players.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **Camp**. No such tab? Open **+ Add-ons** and press **Load** beside CampRevamped.
   *You see your mates as portraits, with **Will hold** under each one.*
2. Stand where the fight should be and press **Set camp here**.
   *A line says "Camp set here." Your mates walk to the spot. Under the portraits stands **Walking**, then **Holding**.*
3. Open **Puller** and choose your fighter.
   *New buttons appear. The line under them says **Paused**: nothing is pulled yet.*
4. Press **Start**.
   *The line says **Pulling**: your fighter goes out and brings a monster. Then it says **Fighting**, and everybody fights at the camp. After the fight the next pull waits until everybody has enough HP and MP.*
5. Press **Camp off**.
   *A line says "Camp lifted. Your squad follows you again."*

That was it. You can fight along, or just stand there: Camp never moves your own character.

![A first camp: set it, choose a puller, Start, one fight, Camp off](media/camp-first-time.gif)

*A drawing with made-up mates, not a picture from the game.*

**Nobody goes out?** The line under the buttons says what the pull waits for. If there is nothing of a good level near you, move on and press **Move camp here**.

**To stop it:** press **Pause** for no more pulls, or **Camp off** to end the camp. In a hurry, type `/suite safe`.

### Tactician: put its advice to work in one fight

You need GambitsRevamped, and at least one mate you gave to it with **Activate**. A mate who casts spells is best, such as a Black Mage, a Red Mage or a White Mage. Choose an easy monster.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **Tactician**. No such tab? Open **+ Add-ons** and press **Load** beside TantaTac.
   *You see **Mode**, and it stands on **Suggest**. Under it: "No confirmed target. Select a living monster."*
2. Attack the monster with your squad, and keep it as your target.
   *After a few seconds the name of the monster stands there, with rows such as **Weak to**. Under **For this fight** stand lines for your mates, for example "Selh nukes with Blizzard", with the reason at the right.*
3. Press **Use these**.
   *First it says "Handing them to Gambits ...". Then the lines that went in turn blue, and beside the button stands "One line is in, until the fight ends." or how many are in. A grey line did not go in, and says why at the right.*
4. Win the fight.
   *The lines are gone by themselves. Your own lines in GambitsRevamped are as they were.*

That was it. Nothing goes in unless you press **Use these**, as long as **Mode** stands on **Suggest**.

![Use these puts the lines in, Take them out takes them back](media/tactician-lines.gif)

*A drawing with a made-up squad and fight, not a picture from the game.*

**No lines?** Not every monster and mate gives one. Try another monster. If a line says "not run by Gambits", that mate is not **Active** in GambitsRevamped yet. "Gambits" on this page is always GambitsRevamped.

**To stop it:** press **Take them out**, or set **Mode** to **Off**. In a hurry, type `/suite safe`.

### Wayfarers: find one PNPC and ask it along

PNPCs are the player-like characters of your world, with lives of their own. No squad is needed for this. Stand in a quiet place, and stay in that area until you are done.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **Wayfarers**. No such tab? Open **+ Add-ons** and press **Load** beside Wayfarers.
   *You see your party and everybody near you.*
2. Press **Party Finder**.
   *A list of PNPCs from the whole world, the nearest level first. If a line says that nobody within 10 levels of yours is in the world, stop here for today: most PNPCs only join somebody near their own level, and they level up as they play.*
3. Press **Alliance**. Open **What for** and choose **Experience points**.
   *You see who would be asked, with job, level and area. Nobody has heard of it yet.*
4. Press **Fill my alliance**.
   *A line says "Asking for your party", and how many of six you are. PNPCs are asked one by one. They can say no.*
5. As soon as the number goes up, press **Stop asking**.
   *The line says how many joined. That PNPC is in your party now. If it was in another area, it comes to you a few seconds later.*

That was it: you found somebody and asked, and they said yes. Next time do not press **Stop asking**, and Wayfarers goes on up to 18.

![Finding PNPCs, seeing who would be asked, and asking the first one](media/wayfarers-first-time.gif)

*A drawing with made-up names, not a picture from the game.*

**Nobody said yes?** The page **Invites** says who said no, and why. You find it under the **three dots**.

**To stop it:** let the PNPC go with the party menu of the game, as you would with a player. `/suite safe` takes back what Wayfarers does, but a PNPC in your own party stays with you.

### AP XI Radar: find one monster and walk to it

You need nothing but yourself. Stand in a field with monsters around.

1. Press the small **TantaSuite** button, or type `/suite`. Choose the tab **AP XI Radar**. No such tab? Open **+ Add-ons** and press **Load** beside AP XI Radar.
   *You see a map with you in the middle and a dot for each monster near you. You see what is around you, not the shape of the zone.*
2. Press **Hunt**, and choose **Up now** in the box at the left.
   *A list of what stands near you. At the right of each name you read how far it is, for example "up, 24y". The y is for yalms.*
3. Click the monster you want.
   *Its row turns blue, and a line says "Hunting every ..." with its name.*
4. Press **Map**.
   *The monster has a larger dot in a colour of its own, and its distance stands beside its name.*
5. Walk that way.
   *The map goes with you, and the number beside the name gets smaller until you stand in front of it.*

That was it. Radar only looks. It does not walk, target or attack for you.

![Choose a monster under Up now, then walk to it by the map](media/radar-first-time.gif)

*A drawing with made-up people and places, not a picture from the game.*

**To stop it:** press **Hunt** and click the same row again. To close Radar, open **+ Add-ons** and press **Unload** beside AP XI Radar.

## 7. The way back

| You want | Do this |
|---|---|
| My mates back to XI Forever, now | Type `/suite safe` |
| One add-on gone | Run the setup, switch it **OFF**, press **Install selected** |
| The last change undone | Setup, **More actions**, **Rollback** |
| Everything as before TantaSuite | Setup, **Back to how it was before TantaSuite**. It goes through every earlier step and can take ten minutes. Let it finish |

![A drawing of the setup window, not a screenshot.](media/setup-rollback.gif)

Close the game and the launcher first, as in step 3. More: [Rollback and remove](Rollback-and-remove).

## Something is not right

- **No button in the game:** is **TantaSuite_Core** ticked in the launcher under **OPTIONS**, **Addons**?
- **The tick is gone after an update of XI Forever:** run the setup and press **Repair**.
- **A mate only stands there:** type `/suite safe`, then `/suite safe off`.
- **Still not right:** [Known issues](Known-issues), or [open an issue](https://github.com/SirTanta/tantasuite-releases/issues). Say your XI Forever version, what you did and what happened.
