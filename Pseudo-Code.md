variables
        pXpos = 0;
        pYpos = 0;
        pYspeed = 5;
        pXspeed = 5;
        setUp = true;
        Canvas//to access canvas html
        canvasContext//set 2D context for function

constants
        P_WIDTH = 10;
        P_HEIGHT = 10;

function canvas set up
       window.onload = function() {
            canvas = document.getElementById('gameCanvas');//canvas html has id of game canvas
            canvasContext = canvas.getContext('2d');

            setInterval(mainLoop, 1000 / 50)// function and frequency of 60 times per second

function updateAll
        playerMove
        drawEnemies
        moveEnemies

function colorRect
        function colorRect(x, y, w, h, color) {
            canvasContext.fillStyle = color;
            canvasContext.fillRect(x, y, w, h);

function that returns player to beginning
        if (enemy.eYpos > pYpos - enemy.eSize && enemy.eYpos < pYpos + P_HEIGHT && enemy.eXpos > pXpos - enemy.eSize && enemy.eXpos < pXpos + P_HEIGHT) {
                    pYpos = canvas.height - P_HEIGHT;
                    playerDeathCount += 1;

Function playerMove
        function playerMove() {
            if (leftKeyPressed && pXpos > 0) {
                pXpos -= pXspeed;
            }
            if (rightKeyPressed && pXpos < 390) {
                pXpos += pXspeed;
            }
            if (upKeyPressed) {
                pYpos -= pYspeed;
            }
            if (downKeyPressed && pYpos < 390) {
                pYpos += pYspeed;
            }

Cases 
	Edge collisions of left and right edges
	pXpos is at the edge but factors in the player width to change xSpeed on when touching not before or past 
	Edge collisions of top and bottom edge 
	pYpos is at the edge but factors in the player width to change ySpeed on when touching not before or past 

bugs

input
left key pressed = move player left
right key pressed = move player right
up key pressed = move player up
down key pressed = move player down