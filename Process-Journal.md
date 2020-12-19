# November 11th, 2020 @ 6:15 PM; The First Step:
Unlike my previous Deathmatch map, Miniature Tribbles, I instantly knew what I wanted to do with this singleplayer map, "The Corrupted Realm". This would be a dark, somewhat spooky map with an interesting backstory, which can be read about in the manifesto. The first aspects I needed to think about were the enemy types, the areas, and the map flow, for which I used a bubble diagram.

## The enemy types are as follows:
* Ranged:
>The ranged enemies used will mostly be the entity, "monster_army". They are able to move around and shoot the player with a shotgun. There will also be the "monster_wizard" entity, which will be able to fly around the player and shoot from above.
* Melee:
>The main melee enemy will be the entity, "monster_knight". They have reasonable health and will follow the player to strike up close. The heavy and dog swarmer enemies also have melee capability.
* Swarmer:
>The main swarmers will be the entity, "monster_dog" and the entity, "monster_fish". The dog is able to move towards the player and has very low health. The fish will only be in water areas and are very similar to the dogs.
* Heavy:
>The heavy enemies will be the entities, "monster_ogre" and "monster_shambler". The ogre will show up multiple times as they are well balanced as heavies, and are easier to take on than the shambler. The shambler will only show up once in the level, as they are quite difficult.

## The areas are as follows:
1) Castle Dungeon:
>The first area will be a castle dungeon. It is here that the player begins as their first main goal is to escape the castle. Once they leave their cell, they will encounter easy enemies.
2) Castle Bottom Floor:
>The dungeon is underground, so naturally, the area the player finds themselves in after leaving the dungeon is the bottom floor of the castle. There will be some more swarmers and melee enemies here and a key that will open a door to the next area.
3) Castle Main Floor:
>Once the player has found the key to the main floor door up the stairs, they will enter the Main Floor area. This area will be larger than the previous two and will lead the player to the top floor. The reason this leads to the top floor is that the main door has been blocked off by debris. The player must find the key to the top floor. There will be some ranged, melee, and swarmer enemies here.
4) Castle Top Floor:
>This area will be the final zone in the castle. There will be some more melee and ranged enemies here. The player will find a broken window that they will be able to jump out of and land in the moat, leading to the next area.
5) Drawbridge/Moat:
>This area will start with the player in the moat and they must find a way up to the small balcony surrounding the castle. They must avoid/kill fish swarmers while doing this. Once they are on the balcony, they will have to lower the drawbridge and fight a shambler heavy. There will be ample cover for the player.
6) City Street:
>Once the player has crossed the drawbridge, they will have to explore the street and defend themselves from all types of enemies until they reach the realm exit which will be a teleporter.
7) Final Area/Level End:
>Here the player will have to solve a simple puzzle to open the gate to the teleporter. There will also be some heavy and melee enemies. Once they reach the teleporter, the level ends.

## Bubble Diagram Describing Level Flow:
![Bubble Diagram](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/Corrupted%20Realm%20Project%20Bubble%20Diagram.png)

# November 24th, 2020 @ 6:55 PM; Topdown Maps:
With the completion of the bubble diagram and the descriptions of each area, the next step was the more in-depth, top-down maps of each area. While they are still a work in progress, there are currently three topdown maps available to see [here](https://github.com/Sebp23/corrupt-realm-project/wiki/Topdown-and-Gameplay-Walkthrough).

# December 3rd, 2020 @ 6:29 PM; Test Gym and Greybox
Now that the top-down maps have been completed, it was time for me to start working on the test gym and the greybox of the level. The test gym allowed me to plan out the metrics of the map before I began. However, as soon as I started working on the greybox, I realized that I wanted the scale of the level to be much larger, so I sort of scrapped the metrics and went with what felt right.

The consequence of this, however, was that I quickly went outside the allowed unit bounds of the editor (Trenchbroom). My first idea was to make the map in the original scale that I was using before I found out it was too big and then scale it all down to fit. The issue with this was that I did not realize that entities (such as player, enemies, and items) could not be scaled down from their original size. This quickly became an issue.

Fortunately, I was able to fix the entire problem simply by resizing pieces of the map and combining areas 6 and 7 to make it all fit in its original scale. This does mean, however, that the topdown maps posted for Area 1, 6, and 7 are no longer accurate, but I will work on making new versions for the future.

If you would like to learn more about this process, check out the [Greybox Page here](https://github.com/Sebp23/corrupt-realm-project/wiki/Greybox)

# December 10, 2020 @ 10:09 PM; Gameplay
With the completion of the greybox and fundamental aspects of the map, it was time to add the gameplay, specifically combat and cover. With this update, enemy entities, health/ammo/armor pickups, and basic cover have been added to the map in the form of pillars and crates. Of course, these are all liable to change over future updates, and likely will after the first playtest, but for now the first pieces of gameplay have been established. To learn more about the gameplay process, check out the [Gameplay Page here](https://github.com/Sebp23/corrupt-realm-project/wiki/Gameplay)

# December 15, 2020 @ 11:08 AM; First Playtest
Since the gameplay fundamentals were complete, it was time to playtest. I managed to get three people to playtest the map for me and fill out a survey. The main theme from the playtests was to add some more cover, and make the flow/path slightly more obvious for the player. You can find more info about it in the [Playtesting wiki page](https://github.com/Sebp23/corrupt-realm-project/wiki/Playtesting) (pdf link in image below):
[![First Playtest PDF](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/PlaytestOneThumb.png)](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/CorruptRealmPlaytestOne.pdf)

# December 16th, 2020 @ 5:14 PM; Texturing and Lighting
After reading through the results of the first playtest, and making some necessary edits to the map, it was time to begin the process of texturing and lighting the map. This was a tough process. Overall, it took a very long time and felt somewhat tedious. However, it paid off in the end, as it gave so much more life to the map. Although it was exhausting, I learned a lot from the process.

Below are some screenshots of the textured and lit map:
![Main Floor](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/CorruptRealm_Main.png)
![Dungeon](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/CorruptRealm_Dungeon.png)

# December 17th, 2020 @ 4:40 PM; Second Playtest
With the texturing/lighting complete, and edits/polishes made, it was time for the second round of playtesting. For the sake of data consistency, I gave this map to the same people who playtested it in the previous round. It was clear, from this round, that there were some significant improvements, as every category saw an increase in its rating. You can find more info about this in the [Playtesting wiki page](https://github.com/Sebp23/corrupt-realm-project/wiki/Playtesting) (pdf link in image below):
[![Second Playtest PDF](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/Playtest2Thumb.png)](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/CorruptRealmPlaytest2.pdf)

# December 19th, 2020 @ 5:51 PM; The Walkthrough
With both playtest rounds completed, and the necessary changes made, I was ready to make the first full walkthrough of the map. To learn more about this, check out the [Walkthrough wiki page](https://github.com/Sebp23/corrupt-realm-project/wiki/Final-Map-Walkthrough) where you can read about my experience during this process. Below is the walkthrough video:

[![The Corrupt Realm Walkthrough](https://github.com/Sebp23/corrupt-realm-project/blob/main/images/QuakeWalkthroughThumb.png)](https://youtu.be/TjHrd92saxE)