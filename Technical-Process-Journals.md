# Technical Process Journal 1
## Luke Goldfain - 9/19/2019

This is a summary of the features I've worked on in the past week for Hangtime.

### Follow Orb:

The follow orb has been in the game for a couple weeks so far. It was a feature suggested by Tim, one of our designers, as a fitting objective system for a more open-space racing game like ours. This week, I worked on allowing it to contain multiple different sets of waypoints, and choose between the sets at random to create a few unique paths for players each time they load up the game. 
This involved going from the single list of Vector3 data points we had before to an object that contains multiple sets of points, and having a random number generator pick one of the sets, after which the orb takes flight in its path of choice. It went smoothly, and now we have multiple different paths, exposed to the editor for changing on-the-fly, to make gameplay just a bit more dynamic.

### UI Elements:

Our UI thus far is pretty barebones, with a lack of clarity evident from casual playtesting. I worked on adding a few new elements to the UI. 
One of these elements was text that appears when the player crosses the finish line to signify that they won. It was clearly jarring to players that once they crossed the finish line, nothing happened except that they couldn't move anymore, so this was necessary to communicate victory or loss to the player.
The other element I added was a supplement to the checkpoint meter, a simple image on the right-hand side of the screen that fills as the player passes through checkpoints on their way to the goal. I added a text component to the meter to give players a concrete understanding of how many checkpoints they'd been through and how many they need, as well as to make it more clear what the meter is for in the first place. Another issue that arose during playtesting was uncertainty over what the meter meant, which usually made sense to players later on during their session. Hopefully after more changes, it will be more immediately clear to players what they're seeing on-screen and what every piece signifies.

# Technical Process Journal 2
## 10/4/2019

This is a summary of what I've worked on since my last entry on Sept 19.

Today was the release of our alpha build. The last couple weeks have ended up having a focus on clarity, visual polish, and ease of use. The majority of the changes here have player experience at the forefront, as playtests informed us of many issues there and we had to prepare for the big wave of playtesting today.

### Player Movement System

Two changes made to the movement system:

* The grappling hook now has travel time and a visual component. Without this, shooting off the grappling hook felt a bit unnatural and it was clearly easy to spam the hook without consequence. Additionally, playtesters referred to it as a "magnet", showing that the concept isn't clearly conveyed. Now that there is travel time, it reads more clearly as a hook and is more difficult to abuse.
* Sliding now has visual feedback. Although sliding has proven a useful tool, many playtesters, even if they read the controls, never noticed any feedback to hitting the slide button and therefore ignored it entirely. The character's camera now lowers during a slide, and while not everyone knows to use it, those that chose to try sliding found it satisfying and immediately understandable. This is without any change in the sliding behavior itself.

### Shaders

I spent a little while implementing the Lightweight Render Pipeline into our project and making a neat shader for checkpoints. With that, we've finally moved away from basic spheres for the checkpoints and I have them looking fairly unique now. The switch to LWRP will hopefully prove to be an upgrade and allow us to quickly implement shaders that make our game look unique, but I'm worried that imported assets might not mesh well with the new pipeline.

### Multiplayer Culling Layers

One big issue found during playtesting was that checkpoints didn't change visually or disappear when a player passed through them, so if they missed one, they had no idea which one they missed and were forced to guess and check. This sucked, and I knew I had to find a way to have checkpoint pass-throughs reflect per player without affecting other players. This turned out to be easier than I thought; it just involved adding new layers for each player's view, along with checkpoints separated into four meshes on each layer. Now, when a player passes through a checkpoint, it disappears for them without affecting other players at all.

### HUD Changes

There have been several important changes to the HUD:

* A checkpoint indicator, showing on-screen the direction of the player's next checkpoint, was implemented. This took a couple steps to bring to fruition after Eric handed me his objective assets. The objective indicator has reference to a list of all placed checkpoints and displays the first checkpoint in that list. It then makes a WorldToViewportPoint call to reflect that checkpoint's position on-screen. Later on, I plan to add proximity detection and the finish zone to the indicator's code.
* Thanks to Eric, the speedometer and compass were compiled into one much smoother HUD element. This is meant to reduce clutter and not force the player to look at too many different parts of the screen for information. 
* To better convey the two grappling modes, an indicator was added next to the new speedometer/compass. It was obviously difficult for players to tell that anything happened when hitting the "switch" button (LB), let alone what the difference was between pulling and swinging. Now that there is an obvious visual response to hitting LB, hopefully players will experiment with swinging and we'll get to know how we can further develop the two grappling mechanics.

# Technical Process Journal 3
## 10/20/2019

This is a summary of what I've worked on since Oct 4.

Unlike the last update, this one covers mostly movement polish and gameplay feel. I came to terms with the fact that a lot of the movement system felt incomplete, and took a hard look at it, as well as adding clarity and polish here and there as it was proven necessary.

### Movement Systems

This section should be separated into several pieces.

* **The Swing Mechanic**

Swinging had a big problem that was confronted by our lead designer Tim and by our professor David. It was nearly useless and had little purpose without the existence of caves and overhangs. Every playtester, even if they experimented with it for a bit, switched back to "pull" mode and stayed there. So, I made a few technically minute but experientially important changes to how swinging worked. 

The main one is that swinging is now omnidirectional; that is, instead of swinging the player directly downward based on a normal vector fixed to the x and z planes, the normal is calculated freely based on the player's current velocity. This way, if you use swing mode and grapple to a point to your side, you'll swing around in a horizontal arc instead of awkwardly falling downwards and swinging up in a small, pitiful, useless vertical arc.

Another big change is the fact that the distance of the player from the point they grapple is fixed at the start of their swing. The way swinging worked before was that when the player starts the grapple, they then fall like normal until they hit their maximum grapple range, at which point the swing takes effect. I had believed that setting a maximum distance which the player must hit before they begin swinging would feel more natural, but it ended up making the mechanic that much more useless, so making the swing have a more immediate effect was clearly necessary.

* **Mid-Air Jumping**

Tim and I got together and racked our brains for a bit about this. Our intention for the mechanic was that it sacrificed momentum for maneuverability, so my early-on answer for that was to have the mid-air jump mostly cut and replace the player's velocity. During playtesting, however, certain players complained that jumping shouldn't cut their momentum. We had to reconcile this, and I decided to take a bit of inspiration from the game _Rocket League_ and have mid-air jumps weigh the player's current velocity more heavily. I set it up so that if the player jumps in a direction opposing their current velocity, it stops them in place, but if they jump in the same direction or perpendicular to it, their forward momentum remains while giving them a bit of extra movement. Hopefully this change will be more satisfying to players and still serve as a powerful maneuverability option.

* **Air Control**

This one was fun to deal with. Air control was already present, but was _very_ slight, to the point where it was completely unnoticeable past 10 mph. My initial solution was to base the amount that momentum is affected on the player's current velocity and be done with it. However, as my friend Mason demonstrated while playtesting, this resulted in the ability to travel incredibly quickly through the air by simply holding a direction. It was possible to immediately hit over 400 mph without even touching the grappling hook. I figured out that if I restricted the air control to a direction at least 70 degrees off from the player's current velocity (as well as dialing the numbers back a little), there was still satisfying air control present without the exploitability. This still may need to be tweaked, but air control should now be at a point where it is clearly useful without circumventing the use of all the other tools at the player's disposal.

### Visual Polish / Clarity

* Sliding now creates dust particles behind the player. This is more for other players' benefit, making it clear that a player is sliding even if they're pretty far away.

* Eric's checkpoint beacons were implemented. This makes it nearly impossible that a player might have trouble finding all the checkpoints that have been placed. Checkpoint beacons also go invisible alongside the mesh when a player hits a checkpoint.

