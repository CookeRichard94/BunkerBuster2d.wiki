These test cases where designed to check if the game has been implemented with full functionality intended.

### Test 1 - Main Menu
When the build is run is the main menu the first scene that appears? **PASS**   

### Test 2 - Main Menu functionality
Does the Play option begin the actual game portion? **PASS**   
Does the options selection bring up a new panel? **PASS**    
Does the quit option quit the application? **PASS**   

### Test 3 - Tutorial
Is the tutorial the next scene in the build? **PASS** 

### Test 4 - Tutorial functionality
Does the button in the tutorial scene send the user to the level 1 scene? **PASS**      

### Test 5 - Player functionality
Does the player controlled character move when intended to and in the correct directions? **PASS**      
Does the player fire a bullet when the left mouse button is clicked? **PASS**   
Does the player aim towards the area that the mouse cursor is on? **PASS**
When the player is hit by bullets do their health points deplete? **PASS**      
When the player kills an enemy is the appropriate score added to the player score? **PASS**     
Is the player object destroyed when health reaches 0? **PASS**       

### Test 6 - Enemy1 functionality
Does the enemy shoot bullets? **PASS**       
Does the enemy fire bullets in 3 second intervals? **PASS**       
Is the enemy destroyed after 3 bullets from the player? **PASS**      

### Test 7 - Bullet functionality
Does the bullet destroy itself on impact with any other object? **PASS**       
Does the bullet apply the appropriate damage to enemies and player? **PASS**       

### Test 8 - Background music
Does background music play on appropriate scenes? **PASS**       

### Test 9 - Door functionality
When colliding with door is player taken to next scene? **PASS**          
Does nothing occur when any object that is not the player collide with the door? **PASS**          

### Test 10 - Health System
Do all objects have appropriate health levels? **PASS**             
When colliding with health pack is 30 health restored for the player? **PASS**           
Is health capped at 100 for the player? **PASS**             

### Test 11 - Enemy2 functionality
Does the enemy shoot bullets? **PASS**           
Does the enemy shoot in intervals of one second? **PASS**          
Does the enemy face the player? **PASS**           
Is the enemy destroyed after 5 bullets from the player? **PASS**            

### Test 12 - Wall functionality
Do all wall objects have appropriate colliders and rigidbodies to stop free movement through walls? **PASS**         

### Test 13 - Boss functionality
Does the boss fire bullets? **PASS**        
Does the boss fire in appropriate intervals? **PASS**            
Does the boss do 30 damage with each hit? **PASS**         
Does the boss take 30 hits to destroy? **PASS**         

### Test 14 - Pause functionality
Does the space bar pause the game? **PASS**          
Is the game background frozen? **PASS**         
Can the game be resumed? **PASS**         
Does gameplay resume at normal pace? **PASS**    
Does the menu option send the player to the main menu? **PASS**   
Does the quit option quit the application? **PASS**   
Is the pause menu present on all appropriate levels? **PASS**    

### Test 15 - Win
When the boss tank is destroyed does the game enter the win scene? **PASS**   
Does the menu option in the win scene revert the player to the main menu? **PASS**     

### Test 16 - GameOver
When the players health reaches 0 is the game over scene entered? **PASS**   
Does the retry option revert the player to the tutorial? **PASS**   
Does the quit option quit the application? **PASS**   

### Test 17 -  Stats Carry Over
Is the correct score carried across levels? **FAIL**   
Is the players health carried across levels? **FAIL**   