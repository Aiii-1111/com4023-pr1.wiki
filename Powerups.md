### Power-ups design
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
