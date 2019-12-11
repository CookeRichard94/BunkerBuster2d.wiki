## Week 1 - September 26th
**(This section is obsolete as the initial design doc I was tasked with has been changed for a different one)**

Received design document for "Waterfall" game, having looked through the document I have determined there are some topics I wish to meet with the designer over and discuss:
* **Player Movement**  
Flowing or in segments
* **Sprite art**
* **Enemy Movement**  

## Week 2 - October 2nd  

Received new design document from new designer Peter Larkin(G00332346). Game has no working title and is intended to be a "Top down rail multi-directional shooter". Initial sprites where deployed with the design document. Looking through the design document there does not appear to be many questions to ask at the current time.

**Self title the game "Bunker Buster"**
This name was derived from the small mention in the design document that the game is set in a military bunker wherein the end goal is to destroy said bunker.

## Week 3 - October 9th 

Created "Level 1" based on potential level design diagram provided in the design document. Decided on aspect ratio to be utilized for the game (16:9). Added a simple background image to serve as the floor for the game(Potentially may be changed later). Added sprites provided by developer to the image in the format of the earlier mentioned level design.
This intended level is designed as a top-down view of a single floor of the bunker where the camera is static and focused on what is in the starting view.

**Issue**     
Provided sprites are displayed incredibly small on game screen and when scaled up are very blurred. To be discussed with designer.

## Week 4 - 16th October

Using the level design created in the previous week I began to add scripts to the player sprite such as a script that allows for player movement controlled by the the directional keys on the keyboard and a boundaries script which limits the player to within the view of the assigned camera. Added the ability for the player to shoot a bullet by clicking the left button of the mouse. 

**Solution**      
After discussing the issue from week 3 with designer it was decided that I would re-create the provide sprites provided using [Piskel](https://www.piskelapp.com/), but in a higher resolution format so to limit the blur effect.

**Issue**      
Though movement and ability to fire weapon has been added, the player sprite is frozen of the z axis, in the position of which the sprite has been drawn.

## Week 5 - 23rd October

Added a new scene which works as a main menu for the game. Contains three buttons on a panel "Play, "Options" & "Quit". The play button begins the game by opening the next scene in the build queue. The options menu opens a new menu which contains a volume slider to control game volume(no real functionality yet) and a "Quit" button which returns the user to the main menu. The "Quit" button on the main menu panel will exit the user from the game entirely.

[Reference for how I created the main menu](https://www.youtube.com/watch?v=zc8ac_qUXQY)

## Week 6 - 30th October 
During this week I added rigid bodies to all objects within the game scenes. The player sprite was determined to be using a dynamic rigid body to allow for the best movement, this was also applied to the bullet prefabs. The enemies within the scene where given kinematic rigid bodies and objects such as walls where given static rigid bodies. The objects where all also given colliders for interaction with other objects. The collider type was determined on the shape of the object that it was being placed on.

**Solution**      
Issue solved for week 4 problem, wherein the player sprite was stuck on the z axis. This was done by using the Mathf.Atan2 function to tie the rotation of the player to aim at the position of the mouse cursor on the screen. I feel this design is suitable for this game as the point and click nature involved in shooting the enemies is a common feature in most shooters. With this in mind it was determined that the game would most likely be deployed only on pc as this point and click feature is a key aspect of the game.

[Reference for where I learned to use Mathf.Atan2 as a solution](https://www.youtube.com/watch?v=LNLVOjbrQj4)

## Week 7 - 6th November

During this week I added a function to the players bullets that they would be destroyed on impact with another object which featured a collider. This was down by employing the Destroy function when collision was detected, another possible solution for this was to add a lifespan to the bullet objects so that they would expire. The need to attach something to destroy the bullets was done because an excess amount of bullet clones in the level would cause intense buffering of the scene. As the bullets where only being destroyed upon collision with another object, 4 barrier objects with colliders where established around the outside of the camera focused on the scene that would destroy any stray bullets fired.

## Week 8 - 13th November

In this week we where to present a prototype to the designer and the lecturer during the weekly lecture. Designer did not attend lecture, so no feedback from them. Lecturer watched a quick play through of the game and noted that the sprites where not up to standard and that I should design new ones and that the opening level was too difficult for a beginner level. 

Added a health system to the enemies within the game. The enemy would have 30 health with each bullet landed from the player taking of 10 of these health points. The enemy object would then be destroyed when the health points reached 0, using the Destroy function. The collision was detected by using the object tags which would then call a method that took the damage as a parameter and subtracted it from the health. This method seems to work consistently so will be applied to each enemy.

## Week 9 - 20th November   

No significant progress was made for this entry as I was working on other projects. Player sprite was changed to resemble a top-down soldier holding a rifle as opposed to the original concept of a green circle provided by designer.

Added background music, which is an 8-bit version of the them for film franchise Beverly Hills Cop, Axel F. This was chosen as I feel it matches the quick pace action present in the game.

[The music](https://www.youtube.com/watch?v=LqlIyzjcj4w)

## Week 10 - 27th November    

No significant progress was made for this entry as I was working on other projects. Enemy sprite was changed to resemble a double barreled turret as opposed to the original concept of a red circle as provided by the designer. Other new designs where created during this week two such as a second enemy type, also a turret but single-barreled, a tank to act as the end boss of the game, a wall to be used by the player as cover and a door to act as a link for the player between the different scenes/levels.

## Week 11 - 3rd December

Implemented a pause menu into each action scene of the game. The pause menus was created using a canvas with a child-object that is a panel. It contains three options, to resume the game, to exit back to the main menu, or to quit out of the application. The pause menu is called when the user pressed the "Space bar", which triggers a boolean value which controls the visibility of the panel to the player. Along with this the calling of the pause menu freezes all game activity in the background by setting the timescale to 0f.

The scene style has also been altered. Originally the camera was clamped on both the x and y axis and did not move. Now after determining that the game would work better with a camera which followed the player along the y axis while also still being clamped along the x axis. This opened up the scenes for more activity and is also more reminiscent of other shooter games. Along with this change in scene style the aspect ratio of the scene has also been changed from 16:9 to 9:16 so as to create a corridor effect on the scene.

Added shooting function to first enemy type. Enemy is static and fires the bullet prefab down using the invokeRepeating method in intervals of 3 seconds. The first enemy type fires two bullets at a time and is designed to be timed so that the player avoids the bullets and moves to it's side where it is easily destroyed.

After discussions with designer it was decided to remove inventory element to contain multiple weapon types as I was struggling to implement the feature and it was deemed non critical to the games mechanics.

[Video used to aid with creation of pause menu.](https://www.youtube.com/watch?v=JivuXdrIHK0)

## Week 12 - 10th December
Created 2 new scenes, a game over scene called when the player object has it's health points reduced to 0 and is destroyed and a win scene which will be entered if the player destroys the tank enemy. The game over screen features a retry option which sends the user back to the starting scene and a quit option which quits the application. The win scene has a button to return the player to the main menu.

Added player health and scores to each scene by using a text box on a canvas which presents the players stats and updates as the players gains score for destroying enemies and depletes health as the player takes damage.

Implemented new enemy types to later scenes, these enemies are similar to the earlier enemies but instead of a double barreled shot have a single fire shot but fire in quicker intervals and have no obvious weak points as they have all been applied methods that have them constantly aim at the player and shoot, these enemies where also given a larger amount of health so as to make for a tougher fight than the earlier enemies.

The boss object was implemented in a much similar way, where the object detects the position of the player and shoots at them, although with increased damage over typical enemies and with highly increased health points to simulate typical boss encounters found in most games.

Created a scene that acts as a tutorial level for the game, it gives some small background information for the games setting along with all of the information the player will need to play the game. At the bottom of the scene is a button which will start the first level of the game.

[The method to have the enemy objects look at the player object was adapted from here](https://answers.unity.com/questions/585035/lookat-2d-equivalent-.html)

**Issue**     
While score can be retrieved from every level of the game, upon entering a new scene the score is reset back to 0.

## Conclusion
Overall, I feel like the development of this game was to an acceptable level. Only two major blocking points where encountered the integration of an inventory system into the game to hold weapons(this segment was agreed to be cut by the designer) and the integration of a continued scoring system where score was carried across multiple levels(this was not specified to be part of the game by the designer, but was something I decided to place in the game as development continued). I feel my designer was helpful when responding to my line of questioning and was open when changes where suggested however sometimes it would take up to 3 weeks to get a response. 

If I was to continue with development of this game I would hope to include both the aforementioned features that where not implemented in this release and would hope to also release a mobile port of the game wherein the player movement could be controlled by a joystick and the aiming direction could either be tied to this joystick using the Mathf.Atan function or tied to another joystick that controls player rotation.