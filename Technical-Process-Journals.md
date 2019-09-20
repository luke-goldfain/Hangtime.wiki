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