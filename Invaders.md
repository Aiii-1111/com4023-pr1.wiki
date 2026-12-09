> Author: [Joshua Walker](https://github.com/GenerousEmber)
# Requirements:
> "The full invaders array should include the three types of aliens. These should move
from side to side, and fire at the player at random. Their speed of movement should increase as the
invaders are reduced in number (from being shot)"
* The full invaders array should include the three types of aliens.
* These should move from side to side, and fire at the player at random.
* Their speed of movement should increase as the invaders are reduced in number (from being shot).

### Invader Design
- base `Invader` class, inherits from `pygame.sprite.Sprite`
- different types of invader are implemented as a class that inherits from `Invader`
- tracked using a `Grid` class which tracks, positions, movement, firing of bullets etc
- The `Boss` class is the only invader which does not inherit from the `Invader` class. This is due to a mix of time constraints and the fact that this invader is unique compared to the rest of the invaders.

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

#### Boss class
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

`move`
- enables the invader to move across the screen constantly

# Implementation
I started by creating a branch called [invader-enemies](https://github.com/Aiii-1111/com4023-pr1/tree/invader-enemies) from the [staging](https://github.com/Aiii-1111/com4023-pr1/tree/staging) branch.
From here I was able to develop my code while merging any changes pushed to the staging branch from my team.
## Tracking development
[Aisha](https://github.com/Aiii-1111) created a list of issues based on the requirements of the assignment, this helped keep track of what tasks has been completed and made it easier to track the purpose behind each PR & commit that I made.
### Issues:
* [Add aliens](https://github.com/Aiii-1111/com4023-pr1/issues/5)
* [Aliens attack player](https://github.com/Aiii-1111/com4023-pr1/issues/7)
* [add alien sprites](https://github.com/Aiii-1111/com4023-pr1/issues/14)
