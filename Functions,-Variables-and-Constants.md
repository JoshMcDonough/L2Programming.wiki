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
var difficulty = ''; var maxSpeed = 0; var minSpeed = 0; var imgAssets; var playerXpos = 0; var playerYpos = 0; var playerXspeed = 5; var playerYspeed = 5; const PLAYER_SIZE = 40; const PLAYER_WIDTH = 37; const PLAYER_HEIGHT = 49; var playerSpriteImgNum = 0; var playerSprites = []; var playertotal = 16; var playerRowCount = 0; var carXpos = 0; var carYpos = 0; var carXspeed = 5; var carYspeed = 5; const CAR_SIZE = 60; var carStart = true; var lives = 5; var level = 1; const UP_ARROW_KEY = 38; const DOWN_ARROW_KEY = 40; const LEFT_ARROW_KEY = 37; const RIGHT_ARROW_KEY = 39; var upArrowKeyPressed = false; var downArrowKeyPressed = false; var rightArrowKeyPressed = false; var leftArrowKeyPressed = false; var starting = true; var gameRun = true; var cars = []; var carTotal = 8; var img = new Image(); var singleLoadImg = true;* 