

### Bullets Design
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