# Robojunk, early test version for Windows

You're a robot in the wild. Walk around, meet the animals, build your own houses, and climb into a giant robot. There are no goals, and nothing is out to get you. You play alone in this version. It's an early test, so some things are unfinished or can break.

**Version 0.23.50, updated January 1, 2027.** This time there are two downloads:

1. **[Download Robojunk.zip](https://github.com/werdnas-claude/robojunk-test/releases/latest/download/Robojunk.zip)** (1.3 GB): the game, with three green valleys.
2. **[Download Robojunk-more-places.zip](https://github.com/werdnas-claude/robojunk-test/releases/latest/download/Robojunk-more-places.zip)** (1.2 GB): six more places. The redwoods, the Black Forest, Nevada, Florida, Siberia and Bora Bora.

Both links start the download straight away. You don't need a GitHub account. The game also runs with the first one alone, and you can add the second one later.

**Played an earlier version?** Your homes come along. If one is in Nevada, Florida, Siberia or Bora Bora, get both downloads. Before you start, delete the old zip and the old **Robojunk** folder. Your homes aren't stored in there. Once you've built in the new version, don't go back to the old one.

## Fixed since version 0.23.49

- **Your robot stays solid.** It no longer flickers while it gets into a bed.
- **E means what you think.** Standing in front of a big gun or a lamp, you get that one, not the bush beside it.
- **Tree houses.** A redwood's branches no longer grow through your room, and the view from above shows houses high up in a tree.
- **Decks.** Pieces of railing no longer stay behind where you add a floor. At a tree house, curved floors snap to the outside of its deck. A wall can stand across a deck when a floor lies beside it.
- **Stairs.** The odd round plate at the top of some stairs is gone.

## New since version 0.23.30

- **Two new places.** The California redwoods, giant trees beside a rough sea, and the Black Forest in Germany, with dark firs around a mountain lake.
- **Animals with a mind of their own.** Elk and deer keep together, rest and lie down, and watch out for you. A bear warns you before it gets serious, so back off slowly. Elk, deer and bears also have new bodies and real voices.
- **Finer guns.** All 13 were rebuilt in more detail. Your robot carries the chosen one on its body and draws it with **5**.
- **Houses over the water.** Build a deck on posts in a lake or the sea, and put your house on it. It works on land, too.
- **Ladders.** Hang one from the edge of a deck, a floor or a flat roof, and climb it, even straight out of the water.
- **Building fits together better.** Lay a floor or a roof partly over another one, and only the gap gets filled. Wide openings get steps that you pull wider with two yellow balls. Stairs reach across a gap, and there are columns for porches and halls. Floors line up with the sides of straight stairs, and more pieces fit inside a dome.
- **A couch for round walls.** Hold it against the wall of a dome, and it bends along. Pull its glowing balls into the room for an L or a U.
- **Lie down in a bed.** Look at one and press **E**. After a moment your robot relaxes.
- **Climb sideways** on walls with hands and feet, and around corners.
- **Smoother saving.** The short stops while the game saves are gone on the laptop we measured.
- **Bigger splashes.** Whatever falls into water makes one now, from your robot to a drone you shot down.
- **Some danger, if you want it.** It's off at the start, and you switch it on yourself. See "Good to know" below.

## How to start

1. Download both zips into the same folder, for example Downloads.
2. Right-click **Robojunk.zip**, choose **Extract All** and press **Extract**. Do the same with **Robojunk-more-places.zip**. Don't change the folder that Windows suggests, and don't start the game from inside a zip.
3. You now have two new folders next to each other. Leave them there. Open **Robojunk**, then the folder **Robojunk** in it, and double-click **Evergreen** (the program, not the folder). The game finds the second download by itself.
4. Windows may show a blue window: "Windows protected your PC". The game has no paid publisher signature yet, so Windows doesn't know who made it. If you downloaded it from this page and want to run it, click **More info**, then **Run anyway**.

   If you see "Couldn't start ..." with "CreateProcess() returned 11c7", Windows' Smart App Control is blocking the game because it isn't signed yet. There's no button to get past it. Please leave the protection on and let us know. You can check whether it's on before you download: Windows Security > App & browser control > Smart App Control settings.

5. If Windows says a file such as VCRUNTIME or MSVCP is missing, look in **READ ME.txt** in the folder. It names the one file to run first.
6. The first start takes longer. Turn the globe with the mouse, click a marked place and arrive there.

**A place says it's in the second download?** Its card on the globe tells you what to do. Usually the second zip isn't unpacked yet, or its folder isn't next to the game's. When that's done, press **Look again** on the card. You don't have to restart the game. Both downloads must be from the same version.

**Playing again later:** your home is saved by itself. Start the game and choose **Go on** in the main menu, and you're back in it. Picking the same place on the globe brings you back to where you left it, too.

## What you need

- Windows 10 or 11, 64-bit
- A graphics card made for games, with DirectX 12 and up-to-date drivers
- 16 GB of memory
- About 2.7 GB of free space for both unpacked folders, plus 2.6 GB for the two zips until you delete them

If the game runs slowly or stutters, press **Esc**, open **Options** and choose **Low** or **Medium** under Graphics preset.

## Good to know

- At the start nothing can hurt you. Under **Esc**, **Rules** you can change that: **Can animals hurt you?** lets a bear or an elk knock you down if you ignore its warnings. With **Can friends fight each other?** your own rocket can hurt you too, even when you play alone.
- Your weapons only hurt targets and practice drones. Animals and houses can't be hurt.
- The trees and the ground change with the season only in Evergreen Valley so far.
- Houses have no built-in lights. At night, press **F** for your robot's lights, or put up a lamp.
- All keys are in **READ ME.txt**, and in the game under **Esc**, **How to play**.
- Your houses are saved on your own PC. Houses from this version may not work in a later one.

## Check your downloads

- SHA-256 of Robojunk.zip: `4687547ed1793a2cb1aa9c2d17c0ebee233e8150bebf2b7e14cb9b4242a9cf0f`
- SHA-256 of Robojunk-more-places.zip: `d48e0bdb9b7c59f5fbaa1c8397106ff4e359b19ba02ec745a9f5d40100895505`

## Credits

The game shows these under **Esc**, **Credits**.

- **Land of Nevada and Florida:** United States 3DEP terrain data courtesy of the U.S. Geological Survey, through Terrain Tiles (Mapzen, Tilezen).
- **Land of Siberia:** ArcticDEM Mosaics, Version 4.1. Porter, C., Howat, I., Noh, M.J., et al., 2023, Harvard Dataverse, https://doi.org/10.7910/DVN/3VDC4W. DEMs created by the Polar Geospatial Center, University of Minnesota, from Maxar (now Vantor) imagery and provided under NSF-OPP awards 1043681, 1559691, 1542736, 1810976 and 2129685. Licence: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/. Changed for the game.
- **Land of Bora Bora:** Shom-SAU, 2015, version of June 30, 2016. http://dx.doi.org/10.17183/LIDAR_POLYNESIE_BOR_V20160630. Licence Ouverte / Open Licence 2.0 (Etalab). Changed for the game.
- **Land of the California Redwoods:** U.S. Geological Survey, 3D Elevation Program. Sea floor: USGS CoNED topobathymetric model of Northern California, 2020, through NOAA Office for Coastal Management.
- **Land of the Black Forest:** Datenquelle: LGL, www.lgl-bw.de, dl-de/by-2-0 (https://www.govdata.de/dl-de/by-2-0). Changed for the game.
- **Pictures:** Ground: Poly Haven, polyhaven.com (CC0). Planets: NASA.
- **Nature sounds:** Animal, stream and wind recordings: National Park Service.
- **Deer calls:** White-tailed deer, iNaturalist observations: Guy Babineau, https://www.inaturalist.org/observations/71396093; Mary Krieger, https://www.inaturalist.org/observations/294229590; Thomas J Nolan, https://www.inaturalist.org/observations/376669369. All CC BY 4.0, https://creativecommons.org/licenses/by/4.0/. Changed for the game.
- **Sound of a hit:** "Blast.wav" by Benboncan, https://freesound.org/s/73005/, CC BY 4.0, https://creativecommons.org/licenses/by/4.0/. Changed for the game.
- **Sound of a hit:** "bulletimpact_wood1.wav" by NoiseCollector, https://freesound.org/s/237448/, CC BY 3.0, https://creativecommons.org/licenses/by/3.0/. Changed for the game.
- **Sound of a hit:** "bulletimpact_wood2.wav" by NoiseCollector, https://freesound.org/s/237447/, CC BY 3.0, https://creativecommons.org/licenses/by/3.0/. Changed for the game.
- **Explosion in water:** U.S. Marine Corps video by Staff Sgt. Dana Beesley, DVIDS 923887, public domain. The appearance of U.S. Department of War (DoW) visual information does not imply or constitute DoW endorsement.
- **Big gun sounds:** U.S. Army, Marine Corps and Navy videos from DVIDS, public domain. The appearance of U.S. Department of War (DoW) visual information does not imply or constitute DoW endorsement.
- **Unreal Engine:** Robojunk uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 – 2027, Epic Games, Inc. All rights reserved.
- **More sounds, with thanks:** Kenney, Fantozzi, TinyWorlds, yörgen (australwaves), RandomMind, CeoxBlackj, qubodup, sonicmariobrotha, AntumDeluge, stephan, gradha, Joseph Sardin (BigSoundBank).
