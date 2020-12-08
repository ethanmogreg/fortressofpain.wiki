My process was basically trial and error. I would have enemy placements and play over and over to see what worked. To my surprise, what I thought was actually going to be difficult was fairly easy. I don't consider myself a good Quake player by any means (I had to use save states to beat a lot of the levels in the actual game), but my level I can beat without using save states. I wonder if that's just because I designed it? 

Here's the area I'm most proud of:

![](https://github.com/ethanmogreg/fortressofpain/blob/main/Map/fortress.png)

What I like about this area is that the way the enemies are positioned makes great use of the map itself, and is how I picture they would actually defend a fortress outside of a game, since there are enemies on the bridge defending the entry, enemies on pillars and enemies on the fortress itself shooting from below. There are also fish enemies in the water below, but I picture them just minding their own business rather than defending the fortress. Either way, I like how there are enemies above, in front of and below the player at all times in this area. 

![](https://github.com/ethanmogreg/fortressofpain/blob/main/Map/lobby.png)

This is the second area I am most proud of. It is similar to the last in that there are enemies above and in front of the player, although none below. I like how the architecture of the fortress itself can be used in the player's advantage, like using the pillars as cover. 

Here are some things that gave me trouble:

![](https://github.com/ethanmogreg/fortressofpain/blob/main/Map/door.png)

For whatever reason, this door when opened triggers the secret areas for the player. I have no idea why it does this since they are not linked at all. I had this problem at the beginning of the level with the first door and I somehow solved that (don't know how) but this I have yet to solve. Because of that I removed all the secret areas after this door since they get triggered by it, for some reason. 

![](https://github.com/ethanmogreg/fortressofpain/blob/main/Map/ramp.png)

I initially placed an enemy on this ramp here, but it got stuck on the ramp and couldn't move at all, so I ended up not having an enemy on the ramp at all. Enemies can walk up the ramp just fine though, but the enemy that starts on it gets stuck. 

![](https://github.com/ethanmogreg/fortressofpain/blob/main/Map/pillars.png)
Initially all the ogres immediately fell off these pillars. To fix this I just added more room for them to walk on the pillars and I feel it actually looks better that way, and they don't fall off anymore.

The final issue I don't have an image for is enemies being triggered when I didn't want them to. Enemies would already be waiting for the player directly behind a door when they shouldn't be. To fix this I checked "ambush" under spawnflags so that they only get triggered after seeing the player, rather than getting triggered from other enemies attacking the player.

Here is a quick five minute video walkthrough of the first part of my map:
[![Video][1]][2]

[1]:https://github.com/ethanmogreg/fortressofpain/blob/main/Map/enemiesvideo.png

[2]:https://www.youtube.com/watch?v=i7dseqKI3Ss&feature=youtu.be&ab_channel=Ethanmogreg

