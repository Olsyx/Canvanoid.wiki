# Canvanoid Wiki

## What is it?
Canvanoid will be a clone of the Arkanoid game. 

The name comes from the choice of using canvas instead of SVG for all the drawing.

## Steps
1. **Done!** : A basic canvas with a board and a moving ball.
2. **Done!** : The ball collides correctly on the board sides.
3. **Done!** : Add another element, so the ball can also collide with it.
4. **Done!** : This element is the Vaus (or paddle), and will move on key press events. 
5. **Done!** : Add bricks. Bricks have a life (number of hits) and collision. Removed when life is 0.
6. Change the bouncing angle and speed of the ball when it hits the Vaus.
7. **Done!** : Balls are deleted if they go beneath the paddle, and reseted for a new game.
8. **Done!** : After all lives are lost, the canvas will show a "GAME OVER" sign.
9. **Done!** : Different types of bricks, with different values for a score.
10. **Done!** : Sequence of levels.
11. **Done!** : Next level appears when all the (not inmortal) bricks are cleared.
12. **Done!** : A big "YOU WON!" sign appears if all levels are cleared.
13. Last level, with the DOH boss and its firing, deadly projectiles. 
14. **Done!** : Nice sprites for the paddle, the ball and the bricks.

## Structure of the game

Executing _index.html_ will open the game. Its content is the canvas and a small launching script.

The main of the game is _canvanoid.js_. It contains the _reset_, _main_, _update_ and _draw_ head functions, which call to the objects' same-named functions for handling of the game.

These objects are _Brick_, _Board_, _Vaus_ and _Ball_. They have been programmed using Object Oriented Design, using the _Solid_ class as a parent to handle collision detection and rectangled-shaped similarities.

Spawning from Solid:
* Board: changes collision detection to be outwards (the ball can not go outside of the range) instead of inwards.
* Brick: adds life loosing after collision.
* Vaus: adds key listeners and changes balls' angles after collision. 

Balls are not considered solid and are passed as a value for the solids to detect collision. Thus, two balls would not collide (but could be implemented by just extending Solid and overriding the drawing functions).

## Collision
To detect collision, every solid object must check every ball on the board. 
A fake bounding box for the ball is used, using its (x,y) coords and radius, and putting it against the solid's own bounding box.
Shoudl they intersect, to properly handle collision, the solid must determine the side of the box the ball hit.
This is done by checking the last position of the ball.
* If lastY - ballRadius > solidY + solidH => then it hit the bottom.
* If lastY + ballRadius < solidY => then it hit the top.
* If lastX + ballRadius < solidX => then it hit the left side.
* If lastX - ballRadius > solidX + solidW => then it hit the right side.

Then, the ball is redirectioned by flipping its movement vector as needed, and repositioned so it never overlaps but rather touches the BBox of the collided solid, for aesthetic purposes.

What do we accomplish with this? We avoid recursion check on the collision. There is a known problem where the object might hit several objects on one frame, which means several recursions to calculate the next position of the ball. By checking its last position, we know exactly where it came from. After the vector is reoriented, the next iteration will check and fix the vector again, for it will collide with the second object. And so on, and so on.
