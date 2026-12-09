### Barrier Design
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