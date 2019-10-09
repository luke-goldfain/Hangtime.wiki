# (09/28 - 10/04)
## Summary
This week was focused on making strides towards delivering a strong Alpha build. From our previous playtesting we came to the conclusion that much of the game was missing clarity, so we sought to solve this problem. Art continued to flesh out the character models and create a modular kit.

## Art
* Songbird textures have been completed, and work on his rig has begun.
* Pinky rig is still in the works but progress is being made.
* Lighting added to the characters.
* Modular kit for the environment is in the works.

![](https://media.discordapp.net/attachments/568099659034263584/629496821575581696/1.JPG)
![](https://media.discordapp.net/attachments/568099659034263584/629496987485470750/2.JPG?width=455&height=671)
![](https://media.discordapp.net/attachments/568099659034263584/629496990237196349/3.JPG)
![](https://media.discordapp.net/attachments/568099659034263584/629501484928729088/unknown.png?width=827&height=670)

## Design
* Rewarded the HUD, changed the assets around to fit a more compact design.
* Began work on powerups but it is currently broken and will likely be fixed in the coming week.
* Pause menu functionality in conflict with the player controller at the moment.
* Updated all documentation and files in the GitHub wiki.
## Programming
* Implemented dynamic objective system.
* Added unique rendering layers for each player.

## Team management overview
* The gameplay loop is complete and playtesting proved that we "found the fun" but it did bring to our attention that some elements of the game design are not nearly as engaging to players as we previously thought. 
* We will be reevaluating the swing mechanic, as most people who played with it seemed to dismiss it after playing around a bit. Most players found the pull to be too effective to justify the use of the swing, and the pull is simply better suited to the environment.
* The speedometer was also less valuable than we previously anticipated. Most players didn't seem curious about their current speed.
* The blue bar we used to indicate how many checkpoints the player has reached was often confusing to the players, so we will be trying a more simplistic approach by listing the number of checkpoints reached on the HUD.