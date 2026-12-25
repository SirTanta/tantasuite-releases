# AP XI Radar: Map pictures

[AP XI Radar](AP-XI-Radar)

**XI Radar includes no map pictures.** They belong to the game and to their authors, so they are not part of this add-on and not part of its repository.

Without pictures XI Radar still works. The radar over the game never needs one, and on the map screen every monster, NM, ??? spot and player around you is drawn on a plain ground. On the Radar tab a line tells you which picture is missing: "Map picture NAME.png is missing. Monsters still show."

## Which pictures it is made for

XI Radar is made for the map packs below. The packs are separate downloads and are not part of this add-on; this page does not say where to get them. The packs you can choose from:

- **Standard (AP Radar 3 maps)**: the main zone maps.
- **Native game maps (from the FFXI DATs)**: maps cut from the game's own files.
- **Remapster (sharper, hand-drawn)**: optional, for many zones. By the Remapster project, shared under CC BY-SA 4.0.
- Special sets for single zones: Limbus, the Sacrarium mazes, the ship, labeled and unlabeled versions and simple Abyssea maps.

The pictures come from AP Radar's map set and from the game's own files, and belong to their original authors. Which part of the world each picture shows (its calibration) is part of XI Radar, and comes from AP Radar; see the file `NOTICE` in the add-on's folder.

## Where to put them

XI Radar looks for a picture in these places, in this order, and uses the first one it finds:

1. The folder you name in **Settings > On the map > Standard maps folder**, if you named one.
2. The folder `maps` inside XI Radar's own folder.
3. For a pack other than Standard: the folder you name in **Map packs folder**, or else the folder `packs` inside XI Radar's own folder, with one folder per pack (`packs\remapster\...`).
4. The `maps` folder of the separate XI Radar program, if its folder `XI Radar` stands beside your `XI Forever Offline` folder. It is only read. No other place is searched for that program; if yours is elsewhere, use **Standard maps folder**.

Keep the file and folder names as the pack has them.

**Tip:** keep the pictures in a folder of your own and enter it under **Standard maps folder** and **Map packs folder**. Then updating or removing XI Radar never touches them.

In TantaSuite, XI Radar's own folder is `plugins\radar` in the TantaSuite folder of Ashita. Alone it is `addons\XIRadar`.

## Choosing a pack

- **Settings > On the map > Map pack for all zones**, or `/xiradar map pack <name>` (without a name it lists the packs). A pack that is not there is marked "(not installed)" and its zones keep the standard map.
- For one zone: **Version for (the zone's name)**, on the same page. A zone with several versions shows the choice; a zone with only one says so.
- After you add pictures, press **Look for map files again**, or type `/xiradar reload data`.

If a pack has no picture for a zone, the standard one is used, and if there is none either, you get the plain ground.
