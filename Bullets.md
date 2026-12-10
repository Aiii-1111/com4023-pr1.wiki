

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

