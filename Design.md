## Classes
### Player
Attributes:
-  lives
- speed
- position (x,y)
### Aliens
Attributes:
- point value
- speed
- type
- health
### Bullets
Attributes:
- type (?)
- speed 
- position (x,y)
### Barrier
- barriers can be implemented as 4 clusters of individual "barrier blocks"
-  barrier blocks can inherit from pygame-ce builtin sprite class
#### Barrier Block Attributes:
- health
- size
- position (x,y)

#### Barrier Attributes:
- sub_blocks (ie instances of BarrierBlock that make up the full barrier)
- anchor point (x,y coordinates to represent the bottom left corner of the barrier)
- shape (2d list of booleans)

## Game loop
**every time the game is (re)started, the following variables need to be (re)set:**
- score (= 0)
- player health (= 3)
- n* barriers (=4)
- individual barrier health (=5)
- n* enemy (=55)
- enemy speed (=1)

**while the game is active, the following aspects need to be continuously updated and/or rendered :**
- player position
- enemy position
- positions of any existing bullets

- n* barriers 
- barrier health
- player health
- n* enemies

- player score

- score display text
- player life display text 

**inputs to detect while game is active:**
- player movement along x axis (using arrow keys)
- player shooting (using spacebar)
- quitting
## Game over and Restart
the game should end when `player.lives == 0`

**while the game is over:**
- the player should be give the option to restart 
- text should be shown to display their final score
- text should be shown to explain how to restart (eg by pressing any key)
