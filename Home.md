# Canvanoid Wiki

## What is it?
Canvanoid will be a clone of the Arkanoid game. 

The name comes from the choice of using canvas instead of SVG for all the drawing.

## Steps
1. A basic canvas with a board and a moving ball. - **Done!**
2. The ball collides correctly on the board sides. - **Done!**
3. Add another element, so the ball can also collide with it. - **Done!**
4. This element is the Vaus (or paddle), and will move on key press events. - **Done!**
5. Add bricks. Bricks have a life (number of hits) and collision. Removed when life is 0. - **Done!**
6. Change of bouncing angle and speed when ball hits the Vaus.
7. Balls are deleted if go beneath the paddle, and reseted for a new game.
8. After three balls are lost, the canvas will show a "GAME OVER" sign.
9. Next level appears when the bricks are cleared.
10. A big "YOU WON!" sign appears if all levels are cleared.
11. Last level, with the DOH boss and its firing, deadly projectiles. 
12. Nice sprites for the paddle, the ball and the bricks.

## Structure of the game

Executing _index.html_ will open the game. Its content is the canvas and a small launching script.

The main of the game is _canvanoid.js_. It contains the _reset_, _main_, _update_ and _draw_ head functions. It creates all the objects we will work with to program the game.

These objects are _Solid_, _Brick_, _Board_, _Vaus_ and _Ball_. They have been programmed using Object Oriented Design, using Solid as a basic parent to hold collision detection and rectangled-shaped similarities.

* Board: changes collision detection to be outwards (the ball can not go outside of the range) instead of inwards.
* Brick: adds life loosing after collision.
* Vaus: adds key listeners and changes balls' angles after collision. 



## Collision