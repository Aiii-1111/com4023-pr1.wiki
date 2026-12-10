# Requirements & logic
> The player should be able to pick up powerups that spawn at the top of the screen and slowly move down towards the bottom

# Development Process
## Implementation
having already implemented the bullets and seeing how the invaders had been implemented, I figured it would be best to use the existing code as a framework for building powerups for increased speed of development and to maintain consistency across the codebase.

The types of powerup I chose to include were a healthup powerup and a speedup powerup.
Healthup powerups grant the player an extra life.
Speedup powerups increase the player's speed for a short period of time.
I chose to use these powerups as I thought they would give the player an exciting advantage in the game without making gameplay too easy.
In a future update of the game, it may be worth adding an option to disable powerups to further increase the difficulty of the game.

One challenge faced when implementing powerups was deciding how to reliably ensure that effects on the player were temporary and the player was reset to its original state after a set period of time.
one method considered was creating a `Timer` class, an instance of which would be set as an attribute of the power once the powerup collided with the player. As I began to actually develop the feature, It became apparent that a whole class just for the timer and that it would be more efficient to allow the powerup manager to keep track of the time expiry

I did consider handling effect stacking, but effects that do have an expiry limit will expire before a new powerup is spawned and collected
The player can stack health above 3, I decided to allow this behaviour for now, to allow players to make full use of the powerup type, however this may also be worth adding in a setting for in the future for players who prefer a higher difficulty level

## Class Design

- implemented somewhat similarly to the bullets and invaders
- different types of powerup are implemented as a class that inherits from `Powerup`
- tracked using a `PowerupManager` class which checks collisions and powerup effect timers

### Powerup class
- base `Powerup` class, inherits from `pygame.sprite.Sprite`
**Attributes:**
- rect as a `pygame.Rect()`
- color as a hex value
- speed is set to 2
- expiry is set to 500 (countdown in ticks for when the powerup should expire)

```
self.rect = pygame.Rect(x, 50, 5, 15)
self.color = color
self.speed = 2
self.expiry = 500
```

**Methods and functions:**
`on_collide`
- overridden by child classes
- kills the sprite from the current group

```
def on_collide(self):

        self.kill()
```

`update_position`
- move powerup down along the y axis
- kills the powerup if the powerup leaves the screen without colliding

```
    def update_position(self):

        if self.rect.y > config.SCRN_HEIGHT:

            self.kill()

        else:

            self.rect.y += self.speed
```
### Powerup child classes
- attributes are inherited from parent class, only the color is uniquely defined here

**Methods and functions**:
`on_collide`
- overrides parent class method
- sprite is killed from current group
- has effect on player (eg health += 1 or increases speed)
- if the effect should disappear after a certain time period (ie it should expire, eg a speed increase powerup), the sprite is added to another sprite group that tracks the time countdown for individual powerups
- if there is no expiry timer, the powerup is killed permanently here

```
player.speed = 5

# remove from active powerups
super().on_collide()

# add to expiry check group
expiry_group.add(self)
```

`on_expiry`
- only exists if the powerup expires
- resets the effect on the player
- kills the powerup (permanently, from all groups)

```
self.kill()
player.speed = 3
```

### PowerupManager class
- the idea of a manager class stems from the use of the `Grid` class used to manage the invaders 
- this class keeps track of all existing powerups

**class variables**
- all_active_powerups as a  `pygame.sprite.Group()`
- powerup_expiry_timers as a `pygame.sprite.Group()`
- powerup_ids as a tuple. There should be 1 id for each type of powerup that exists

```
all_active_powerups = pygame.sprite.Group()
powerup_expiry_timers = pygame.sprite.Group()
powerup_ids = (1, 2)
```


**class methods**

`spawn_powerup`
 - spawns powerups at regular time intervals
 - uses random module to select a powerup_id and instantiate a corresponding powerup object
 - can be relatively easily extended to include other types of powerup using the switch case statement 

```
        if ticks % 1200 == 0:

            # select a powerup to spawn

            new_id = random.randint(cls.powerup_ids[0], cls.powerup_ids[-1])

            # generate x spawn pos

            x = random.randint(50, config.SCRN_WIDTH - 50)

            # spawn powerup based on id

            match new_id:

                case 1:

                    cls.all_active_powerups.add(HealthUp(x))

                case 2:

                    cls.all_active_powerups.add(SpeedUp(x))
```

`detect_collisions`
- similar in function to collision detection in bullets.py
- detects collisions between powerups and player only

```
        hits = []

        hits.extend(pygame.sprite.spritecollide(player, cls.all_active_powerups, True))

  

        for obj in hits:

            obj.on_collide(player, cls.powerup_expiry_timers)
```

`check_powerup_expiry`
- checks each powerup impacting the player and checks if its completed the expiry countdown
- if the countdown is completed, the effect of the powerup is removed from the player

```
        for timer in cls.powerup_expiry_timers:

            timer.expiry -= 1

            if timer.expiry <= 1:

                timer.on_expiry(player)
```

`update_all`
- simply updates the position of each powerup in all_active_powerups and draws them to the screen

# Testing
to ensure that the powerups work correctly, the following 4 conditions need to be met:
1. powerups spawn at random x positions
2. powerups collide with the player
3. powerups affect the player's attributes
4. powerup effects expire correctly where needed
## Do powerups spawn at random x positions?
when spawning a powerup, the python random module is used to generate a random x position:

```
x = random.randint(50, config.SCRN_WIDTH - 50)
```
## Do powerups collide with the player?
powerup collision with the player is detected by the powerup manager similarly to collisions in bullet.py

```
@class method
def detect_collisions(cls, player):

        hits = []

        hits.extend(pygame.sprite.spritecollide(player, cls.all_active_powerups, True))

  

        for obj in hits:

            obj.on_collide(player, cls.powerup_expiry_timers)
```

## Do powerups affect the player's attributes?
the oncollide method for each powerup specifies how the player should be affected

for the HealthUp powerup:
```
def on_collide(self, player, expiry_group):

        player.speed = 5

        # remove from active powerups

        super().on_collide()

        # add to expiry check group

        expiry_group.add(self)
```

for the SpeedUp powerup
```
def on_collide(self, player, *args):

        player.health += 1

        super().on_collide()
```

## Do powerup effects expire correctly where needed?
when a temporary effect powerup collides with the player, they are moved to a `pygame.sprite.Group()` to track expiry:
```
powerup_expiry_timers = pygame.sprite.Group()

# In the powerup on_collide method, where expiry group is passed as a parameter:
# add to expiry check group
        expiry_group.add(self)
```

the powerup will then iterate through all the powerup timers, removing the effect (by running the) when the expiry reaches 0:

```
    def check_powerup_expiry(cls, player):

        for timer in cls.powerup_expiry_timers:

            timer.expiry -= 1

            if timer.expiry <= 1:

                timer.on_expiry(player)
```

```
def on_expiry(self, player):

        self.kill()
        
        # the player is reset to normal

        player.speed = 3
```

maybe in the future, it would be better to store the player's default speed in config.py as a constant to avoid discrepancies between files if the default player speed were to be changed
## Evidence
the success of all the above testing conditions can be seen in the following clips:

for the speedup powerup
here we can see the player collides with the powerup, the speed increases for a few seconds before returning to normal

https://github.com/user-attachments/assets/bbdc0237-7494-47de-87fd-67f554284db4


for the healthup powerup
here we can see the player collides with the powerup, the player's health increments by 1

https://github.com/user-attachments/assets/869be01f-18ea-47ad-aeeb-8d52d6979484

