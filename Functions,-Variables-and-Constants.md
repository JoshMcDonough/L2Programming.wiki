# Function
* function mainLoop the mainloop is an infinite loop that is used to run the program.
* function carDraw this function renders and draws the cars and enemies.
* function CarMove this function moves the cars and enemies.
* function makeCar this function randomises the spawning of the cars and enemies in their chosen lanes.
* function keyPressed this function tells the player to move when the one of keys is pressed.
* function keyReleased this function tells the player to stop moving when the key is released.
* function playerAnimate this function makes the player animate when the corrosponding key is pressed going through the chosen layers.
* function startPos this function places the player in the start position.
* function drawingImg This draws the player and cars.
* function colorRect This draws the game over screen.
* function drawBg This draws the background.
* function drawText This draws the text for lives and score on the screen.

# Variables
*** drawText vars**
        var username, 
        var userNamePass,
        var difficulty,
        var pass,
        var score,
        var lives, 

*** speed for cars (loop)**
        var maxSpeed, 
        var minSpeed, 

*** Player Variables**
        var playerXpos,
        var playerYpos,
        var playerXspeed, 
        var playerYspeed,
 
*** player movement variables**
        var leftKeyPressed, 
        var rightKeyPressed, 
        var upKeyPressed,
        var downKeyPressed, 

***  player spriteSheet variables**
        var playerSrcX, 
        var playerSrcY,
        var playerSpriteImgNum,
        var playerSprites, 
        var playertotal, 
        var playerRowCount,
        var antiFrameRate,

*** Cars Variables**
        var cars,
        var totalCars,
        var carLane,

*** Game starting variables **     
        var startingPos,
        var gameRun,

*** car variables**
            var carXpos,
            var carYpos,
            var carDwidth,
            var carDheight,
            var carDxpos,
            var carDypos,
            var carXspeed,

*** Image Variables**
            var player, 
            var carImg, 
            var bgImage, 

# Constants
*** Player Constants**
        const PLAYER_SIZE,
        const PLAYER_WIDTH, 
        const PLAYER_HEIGHT,

*** Player Movement Constants**
        const LEFT_KEY,
        const RIGHT_KEY,
        const UP_KEY, 
        const DOWN_KEY,

*** Car Constants**
        const CAR_WIDTH,
        const CAR_HEIGHT