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

## Major Challenges
### Grid setup
The first problem I faced was how to lay out the invaders in a grid. Since the original game used a 5x11 grid on a 4:3 aspect ratio, I had to write some code to determine the total height and width of the script as well as it's location on the screen.

Another issue I realised I would have is rendering each invader on the grid. I could easily add the invaders to a numpy array representing the grid, but translating their positions in the array to a position in the grid on the screen would be another issue.
#### Solution:
I wrote a portion of code in `invaders.py` which would calculate the optimal width and height for each invader (assuming the gaps between invaders were 1/3 of their width) based on the screen resolution set in `config.py`. Then I used this to calculate the total width and height of the grid.

I then wrote the `set_pos` function in the `Invader` class which would take the index of the selected invader in the 2D numpy array and map that into an x and y coordinate on the screen. These coordinates were calculated by `grid_x + x * (invader_w + gap_x)` and `grid_y + y * (invader_h + gap_y)` for the x and y coordinates respectively.

### Getting the invaders to move
The next issue I faced was figuring out how I wanted the invaders to move. Since there were 55 invaders (excluding the boss which simply moves left to right), I needed a way to tell each one how far to move, what direction to move in and when to move. 

#### Solution:
Quickly searching on google, I found that the original game moved all of the invaders every 55 frames, so this is the value that I used.
I also found that in the `main.py` file, a variable for recording the number of ticks (frames) that had passed was already being used, so I decided it would be easiest to pass this value into a function in invaders.py.

I decided that the grid class should be the section of code to host the direction, speed and other related movement variables. This is because storing the variables in the invader class would only lead to duplicate variables for every invader, and would also require every single invader to have their direction and speed to be updated each time it was changed. Keeping the movement variables in the grid provided a much simpler solution as there would only ever be one grid object ever initialised at a time.

After some testing, I realised that since the grid moves in steps instead of a constant smooth movement, developing a step counter for the current position of the grid (relative to the starting position) would be the easiest solution. 

I also needed to find a way for the grid to decide when the invaders hit the side of the screen and to move down. I originally planned on a solution that would calculate the number of steps needed to reach the side of the wall. But I then realised that since the resolution is unlikely to change, the simpler solution would simply be to test how many steps it takes to reach the end of the wall and then hard code it into the program (this was found to be 6 steps initially and 12 steps every other time). Once again, the invader positions would be updated using this value:
`set_pos(c + self.stepx, r + self.stepy)`