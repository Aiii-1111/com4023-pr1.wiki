## Classes
### Player
**Attributes:**
-  lives
- speed
- position (x,y)

**Methods & functions**
`update_position`:
- take in player input from arrow keys
- update position along x axis
### Aliens
- base `Invader` class, inherits from `pygame.sprite.Sprite`
- different types of invader are implemented as a class that inherits from `Invader`
- tracked using a `Grid` class which tracks, positions, movement, firing of bullets etc
#### Invader class
**Attributes:**
- point value (different for each type)
- health 
- image (different for each type)
- dead (bool to determine if an invader should be rendered or not)

**Methods and functions:**
`take_damage`
- so that invaders are destroyed when the collide with player bullets
- `kill()` sprite from group

`shoot`
- fire bullets at the player at regular intervals
#### Invader child classes
**Attributes:**
- inherited from `super()`
- rect is set using the image
#### Grid class
**Attributes:**
- direction = 1 (track which way the invaders are moving)
- speed = 1 (increases with time)
- stepx = -0.1 (these 3 variables keep track of overall grid position)
- stepy = 0
- moveCount = 0
- grid = 2d array that stores invaders
- group as a `pygame.sprite.Group()` (mainly useful for collision detection)
- max_bullets = 0 so that invaders can shoot more bullets with increasing waves

**Methods and functions:**
`trigger_move` and `move`
- move whole grid at regular intervals (based on speed)
- speed increases when n* invaders is below a certain amount

`trigger_shoot`
- at regular intervals
- selects a random invader to fire a bullet at the player
- runs invader.shoot() for selected invader

`render_all`
- render all not dead invaders
### Bullets
- uses a bullet class to instatiate and keep track of all existing bullets

**Object attributes:**
- x,y coordinates
- speed = 15
- colour set to yellow `(255, 255, 0)`
- rect as a `pygame.Rect()`

**Class variables**
- player_bullet as a `pygame.sprite.GroupSingle()` (since the player can only have 1 bullet at a time)
- invader_bullets as a `pygame.sprite.Group()`

**Class methods:**
`detect_playerbullet_collisions`
- detects collisions between the player bullet and:
	1. barriers
	2. invaders
- deteriorates health accordingly

`detect_invaderbullet_collisions`
similar to `detect_playerbullet_collisions`
- detects collisions between the invader bullets and:
	1. barriers
	2. player
- deteriorates health accordingly
### Barrier
- barriers can be implemented as 4 clusters of individual "barrier blocks"
-  barrier blocks can inherit from pygame-ce builtin sprite class
#### BarrierBlock class
**Attributes:**
- health = 5
- size = 25
- position (x,y)
#### Barrier class
**Attributes:**
- sub_blocks (ie instances of BarrierBlock that make up the full barrier) as a `pygame.sprite.Group()`
- anchor point (x,y coordinates to represent the bottom left corner of the barrier)
- shape (2d list of booleans)

 **methods & functions:**
`take_damage()`
- when a collision is detected with a barrier
- subtract barrier health by 1
- update image to match health
- destroy barrier if health is 0

`new_barrier_cluster`
- initialises a group of sub_blocks and links them to the barrier object, 
- iterates through shape array to arrange blocks into a barrier shape
### Power-ups
- implemented somewhat similarly to the bullets
- base `Powerup` class, inherits from `pygame.sprite.Sprite`
- different types of powerup are implemented as a class that inherits from `Powerup`
- tracked using a `PowerupManager` class which checks collisions and powerup effect timers
#### Powerup class
**Attributes:**
- rect  as a `pygame.Rect()`
- color (hex value)
- speed = 2
- expiry = 500 (countdown in ticks for when the powerup should expire)

**Methods and functions:**
`on_collide`
- overridden by child classes
- kills the sprite from the current group

`update_position`
- move powerup down along the y axis
- kills the powerup if the powerup leaves the screen without colliding
#### Powerup child classes
- attributes are inherited from parent class, color is uniquely defined here

**Methods and functions**:
`on_collision`
- overrides parent class
- sprite is killed from current group
- has effect on player (eg health += 1 or increases speed)
- if the effect should disappear after a certain time period (ie it should expire, eg a speed increase powerup), the sprite is added to another sprite group that tracks the time countdown for individual powerups
- if there is no expiry timer, the powerup is killed permanently here

`on_expiry`
- only exists if the powerup expires
- resets the effect on the player
- kills the powerup (permanently)

#### PowerupManager class

**class variables**
- all_active_powerups as a  `pygame.sprite.Group()`
- powerup_expiry_timers as a `pygame.sprite.Group()`
- powerup_ids as a tuple

**class methods**
`spawn_powerup`
 - spawns powerups at regular time intervals
 - uses random module to select a powerup_id and instantiate a corresponding powerup object

`detect_collisions`
- similar in function to collision detection in bullets.py
- detects collisions between powerups and player only

`check_powerup_expiry`
- checks each powerup impacting the player and checks if its completed the expiry countdown
- if the countdown is completed, the effect of the powerup is removed from the player

## Game loop
**every time the game is (re)started, the following variables need to be (re)set:**
- score (= 0)
- player health (= 3)
- n* barriers (=4)
- individual barrier health (=5)
- n* enemy (=55)
- enemy speed (=1)

- powerups are reset

**while the game is active, the following aspects need to be continuously updated and/or rendered :**
- player position
- enemy position
- positions of any existing bullets

- detecting collisions between the player and any bullets/ powerups
	- updating related player stats accordingly 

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
	- can also be given the option to return to the home screen