These test cases where designed to check if the game has been implemented with full functionality intended.

### Test 1 - Main Menu
When the build is run is the main menu the first scene that appears?

### Test 2 - Main Menu functionality
Does the Play option begin the actual game portion?   
Does the options selection bring up a new panel?    
Does the quit option quit the application?

### Test 3 - Tutorial
Is the tutorial the next scene in the build    

### Test 4 - Tutorial functionality
Does the button in the tutorial scene send the user to the level 1 scene?    

### Test 5 - Player functionality
Does the player controlled character move when intended to and in the correct directions?    
Does the player fire a bullet when the left mouse button is clicked?    
Does the player aim towards the area that the mouse cursor is on?     
When the player is hit by bullets do their health points deplete?    
When the player kills an enemy is the appropriate score added to the player score?    
Is the player object destroyed when health reaches 0?    

### Test 6 - Enemy1 functionality
Does the enemy shoot bullets?    
Does the enemy fire bullets in 3 second intervals?     
Is the enemy destroyed after 3 bullets from the player?    

### Test 7 - Bullet functionality
Does the bullet destroy itself on impact with any other object?    
Does the bullet apply the appropriate damage to enemies and player?    

### Test 8 - Background music
Does background music play on appropriate scenes    

### Test 9 - Door functionality
When colliding with door is player taken to next scene?    
Does nothing occur when any object that is not the player collide with the door?    

### Test 10 - Health System
Do all objects have appropriate health levels?     
When colliding with health pack is 30 health restored for the player?    
Is health capped at 100 for the player?      

### Test 11 - Enemy2 functionality
Does the enemy shoot bullets?    
Does the enemy shoot in intervals of one second?    
Does the enemy face the player?     
Is the enemy destroyed after 5 bullets from the player?    

### Test 12 - Wall functionality
Do all wall objects have appropriate colliders and rigidbodies to stop free movement through walls?   

### Test 13 - Boss functionality
Does the boss fire bullets?    
Does the boss fire in appropriate intervals?     
Does the boss do 30 damage with each hit?     
Does the boss take 30 hits to destroy?   

### Test 14 - Pause functionality
Does the space bar pause the game?    
Is the game background frozen?    
Can the game be resumed?     
Does gameplay resume at normal pace?    
Does the menu option send the player to the main menu?    
Does the quit option quit the application?    
Is the pause menu present on all appropriate levels?   

### Test 15 - Win
When the boss tank is destroyed does the game enter the win scene?    
Does the menu option in the win scene revert the player to the main menu?    

### Test 16 - GameOver
When the players health reaches 0 is the game over scene entered?   
Does the retry option revert the player to the tutorial?    
Does the quit option quit the application?   

### Test 17 -  Stats Carry Over
Is the correct score carried across levels?   
Is the players health carried across levels?   