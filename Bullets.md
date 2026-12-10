# Requirements
> Both the player and the invaders/ aliens should be able to shoot bullets and collide/ take damage from opposing bullets
# Development Process
## Implementation
While implementing the bullets, I attempted to write the bullet class separately as a class that just created bullets and updated their position, while implementing bullet collision for each other component individually. This resulted in overly complex code and issues with scope for the player and invaders etc.

From here I tried implementing all of the collision detection within bullets.py

One major issue encountered regarding the collision detection was that bullets would not consistently collide with the invaders. Sometimes, the bullets would collide with the invader and successfully kill the invader and sometimes, the bullet would pass straight through all 5 rows of invaders and leave the screen.
Initially I suspected an issue regarding timing/ logic within the main game loop. I made adjustments to the game loop, ensuring that all object positions were updated before collision detection took place, and that everything was drawn to the screen last. This did seem to improve the rate of successful collisions, but the issue was not fully fixed.
From here, read through both bullet.py and invaders.py to look for logic/ runtime errors. I found that the size of the rect for the invaders was being taken from the invader image, before the image was resized, resulting in the invader rect attribute being smaller than the image. after rectifying the discrepancy in rect size, the collision detection functioned as intended. However time spent debugging this issue caused delays in implementing other features.
## Class Design
- bullets are implemented using a single `Bullet` class to instatiate and keep track of all existing bullets
- bullets  inherit from pygame-ce builtin sprite class
### Bullet class
**Object attributes:**
- position (x, y co-ordinates)
- speed is set to 15
- colour is set to yellow, `(255, 255, 0)` in RGB values
- rect as a `pygame.Rect()`
```
self.x = x
self.y = y
self.speed = 15
self.colour = (255, 255, 0)
self.rect = pygame.Rect(self.x, self.y, 5, 15)
```

**Class variables**
- player_bullet is implemented as a `pygame.sprite.GroupSingle()` (since the player can only have 1 bullet at a time)
- invader_bullets is implemented as a `pygame.sprite.Group()`

```
    player_bullet = pygame.sprite.GroupSingle()

    invader_bullets = pygame.sprite.Group()
```

**Class methods:**

`detect_playerbullet_collisions`
- detects collisions between the player bullet and:
	1. barriers
	2. invaders
- then subtracts 1 from their health accordingly when a collision is detected

`detect_invaderbullet_collisions`
this method is similar to `detect_playerbullet_collisions`
- detects collisions between the invader bullets and:
	1. barriers
	2. player
- decrements health accordingly

```
    @classmethod

    def detect_invaderbullet_collisions(

        cls, player: pygame.sprite.Sprite, barriers: list

    ) -> None:

        hits = []

  

        # invader bullets & player

        if pygame.sprite.spritecollide(player, cls.invader_bullets, True):

            player.take_damage()

  

        # invader bullets & barriers

        for barrier in barriers:

            hits.extend(

                pygame.sprite.groupcollide(

                    barrier.sub_blocks, cls.invader_bullets, False, True

                )

            )

  

        for obj in hits:

            obj.take_damage()
```

`update`
- this method iterated through all existing bullet sprites (for the player and enemy) and updates their positions
```
        # player bullets

        # update position and draw to screen

        if cls.player_bullet.sprite:

            bullet = cls.player_bullet.sprite

            bullet.rect.y -= bullet.speed

            pygame.draw.rect(screen, bullet.colour, bullet.rect)

  

            # kill a bullet when it leaves the screen

            if bullet.rect.y <= 0:

                bullet.kill()

  

        # enemy bullets

        # update and draw

        for bullet in cls.invader_bullets.sprites():

            bullet.rect.y += bullet.speed

            pygame.draw.rect(screen, bullet.colour, bullet.rect)

  

            # kill bullet when it leaves the screen

            if bullet.rect.y >= config.SCRN_HEIGHT:

                bullet.kill()
```

# Testing

to ensure that the bullets work, 4 conditions need to be met
1. the player can shoot 1 bullet at a time
2. the invaders can shoot multiple bullets at a time
3. the player's bullet can collide with the barriers and the invaders
4. the invader bullets can collide with the players and the barriers
## Can the player shoot 1 bullet at a time?
in bullet.py, the player bullet is stored in a `pygame.sprite.GroupSingle()` so that only 1 can exist at a time:

```
player_bullet = pygame.sprite.GroupSingle()
```

in player.py, the shoot method checks if a player bullet exists before shooting a new one:

```
if not bullet.Bullet.player_bullet:

            bullet_x = self.x + 22

            bullet_y = self.y - 20

            bullet.Bullet.player_bullet.add(bullet.Bullet(bullet_x, bullet_y))
```

## Can invaders shoot multiple bullets at a time?
in bullet.py, the invader bullets are stored in a `pygame.sprite.Group()` so the game can track multiple invader bullets:

```
invader_bullets = pygame.sprite.Group()
```

## Can the player's bullet collide with the barriers and the invaders?

in the class method detect_playerbullet_collisions, only collisions between the bullet and invaders/ barriers are checked:
`
```
   @classmethod

    def detect_playerbullet_collisions(

        cls, invaders: pygame.sprite.Group, barriers: list

    ) -> None:

        hits = []

        # player bullets & invaders

        hits.extend(

            pygame.sprite.groupcollide(invaders, cls.player_bullet, False, True)

        )

        # player bullets & barriers

        for barrier in barriers:

            hits.extend(

                pygame.sprite.groupcollide(

                    barrier.sub_blocks, cls.player_bullet, False, True

                )

            )

  

        for obj in hits:

            obj.take_damage()
```
## Can the invaders' bullets collide with the barriers and the player?

in the class method detect_invaderbullet_collisions, only collisions between the bullet and player/ barriers are checked:
`
```
     @classmethod

    def detect_invaderbullet_collisions(

        cls, player: pygame.sprite.Sprite, barriers: list

    ) -> None:

        hits = []

  

        # invader bullets & player

        if pygame.sprite.spritecollide(player, cls.invader_bullets, True):

            player.take_damage()

  

        # invader bullets & barriers

        for barrier in barriers:

            hits.extend(

                pygame.sprite.groupcollide(

                    barrier.sub_blocks, cls.invader_bullets, False, True

                )

            )

  

        for obj in hits:

            obj.take_damage()
```

## Evidence
 This short screen recording demonstrates the success of all above criteria


https://github.com/user-attachments/assets/988a29d3-9b6f-4396-970a-eb21935719fd

