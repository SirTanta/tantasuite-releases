# AP XI Radar: Install

[AP XI Radar](AP-XI-Radar)

XI Radar is not published yet, so there is no download link on this page. When it is, it comes the same two ways described here. You need:

- XI Forever Offline v0.5.0 or v0.5.7 (TantaSuite 0.1.8 was tried there in the game only briefly), with Ashita v4 (the one XI Forever installs).
- For the TantaSuite way, TantaSuite itself. For the alone way, nothing else.

The names the add-on uses from Ashita were looked up, outside the game, in the Ashita that XI Forever v0.5.0 installs, and for an earlier build also for v0.5.1 to v0.5.3. That shows the names exist, not that they behave. XI Forever v0.5.7 installs the same Ashita as v0.5.0.

## With the TantaSuite setup

This is the way if you use other TantaSuite add-ons or want one window for all of them.

1. Close the game and stop the server.
2. Unpack the whole TantaSuite ZIP, inside your XI Forever Offline folder or anywhere else.
3. Start **TantaSuite Setup.bat**. Switch **AP XI Radar** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_XIRadar** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`. If there is no **AP XI Radar** tab, open **+ Add-ons** and press **Load**.

The same setup updates, repairs and removes. **More actions**, **Rollback** puts everything back as it was before the last change.

Radar lives in the TantaSuite folder of Ashita, as the plugin `radar`. Nothing is drawn over the game at first: the radar over the game is off until you turn on **Overlay** (see [Using it](AP-XI-Radar-Using-it)).

If the setup finds an older XI Radar (the add-on in your Ashita, or the program in or beside your game folder), it says so. See [Coming from an older Radar](AP-XI-Radar-Coming-from-an-older-Radar).

## Alone, as the add-on XIRadar

1. Put the folder `XIRadar` into the `addons` folder of Ashita, so that `addons\XIRadar\XIRadar.lua` exists.
2. In the game, type `/addon load XIRadar`.
3. The radar over the game is on at first. `/xiradar radar` opens the Radar window, `/xiradar hunt` the Hunt window and `/xiradar settings` the Settings window. The key **M** opens the Radar window too.

To have it every time, add the line `/addon load XIRadar` to the script your Ashita starts with.

**Not both at once.** If XI Radar is loaded alone, Radar in TantaSuite waits and says so on its tab: "XI Radar is also loaded as its own add-on, so this one is waiting." Type `/addon unload XIRadar` to use it in the box. Both would bind the same keys and draw the same radar.

## Update

- **TantaSuite:** run the setup again from the newer package. It keeps your settings.
- **Alone:** type `/addon unload XIRadar`, replace the `XIRadar` folder with the new one, and type `/addon load XIRadar`. Your settings and marks are kept in `config\addons\XIRadar` of Ashita and are not touched.

- **XI Forever itself:** on v0.5.7, do not update past it yet. Update in the XI Forever launcher goes to the newest version. That is v0.5.8 now, and this alpha does not install on it. If you move from v0.5.0 to v0.5.7, back up the database of your game first: my Rollback takes back only what TantaSuite changed, not the update of XI Forever. How to do it, step by step, is on the page [Install](Install) of this wiki.

## Remove

- **TantaSuite:** start the setup, switch **AP XI Radar** to **OFF** and press **Install selected**, or use **More actions**, **Rollback** to go back one change. Your settings stay in `Ashita\config\addons\TantaSuite` until you ask the setup to remove them too.
- **Alone:** type `/addon unload XIRadar`, then delete the `XIRadar` folder. To remove your settings as well, delete `config\addons\XIRadar` of Ashita.
