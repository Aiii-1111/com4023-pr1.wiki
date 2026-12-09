# Requirements & logic

## Requirements
According to the assignment brief:

>The four green barriers should diminish every time they are shot by both the invaders and the defender/player.

# Development Process
## Implementation
I initially struggled with deciding how to go about implementing the barriers in the first place as I had 2 ideas:
1. use static images that change when the barriers detect a collision the disappear when barrier health reaches 0
2. let a section of the barrier degrade/ disappear within a certain radius from where the bullet collided with the barrier

It was eventually decided that the most appropriate way to implement the barriers would be using option 1 due to time constraints caused by delays in ensuring that the bullet collision detection was fully functional

several issues were opened on GitHub as part of the add-barriers milestone, to help keep track of general development progress
## Development

### Development Process
- development of the barriers began with creating a basic class for the barriers that defined:
	- size (int)
	- shape (2d list)
	- health (int)
	- sub_rects (list of pygame.Rect() object)
	- x and y co-ordinates (both ints)
-  this basic class was used to write a method to create a barrier "cluster" from several pygame.Rect() objects

```
class Barrier(pygame.sprite.Sprite):

    def __init__(self, x, y):

        super().__init__()

        self.health = 5

        self.shape = [[1,1,1,1],

                    [1,0,0,1]]

        self.size = 10

        self.rect = pygame.Rect(x, y, self.size, self.size)
```

- another method was defined to use builtin pygame drawing functions to output the blocks onto the game screen by iterating though the list of sub_blocks
- this was successful in terms of drawing blocks to the screen, however, all of the rects were being drawn in the same position
```
    def new_barrier(self, surface: pygame.Surface, color: str):

        for y in range(len(self.shape)):

            for x in range(len(self.shape[y])):

                if self.shape[y][x]:

                    self.subrects.append(pygame.draw.rect(surface=surface, color=color, rect=self.rect_base))

        print(self.subrects)

    def draw_barrier(self, surface, color):

        for i in range(len(self.subrects)):

            pygame.draw.rect(surface=surface, color=color, rect=self.subrects[i])
```

- from here focus moved to drawing each rect in the correct position,
- this was done by encapsulating the x and y co-ordinates to give an immutable "anchor point" to the barrier, from which the position of each individual rect could be calculated iteratively in the existing method to create a barrier cluster 
- It was then possible to fully draw and implement 4 barriers correctly drawn and spaced out in the main game screen

```
    def new_barrier_cluster(self, surface: pygame.Surface, color: str):

        rect_y = self.get_y()

        for y in range(len(self.shape)):

            rect_x = self.get_x()

            for x in range(len(self.shape[y])):

                if self.shape[y][x]:

                    self.sub_blocks.append(pygame.draw.rect(surface=surface, color=color, rect=pygame.Rect(rect_x,rect_y,self.block_size,self.block_size)))

                rect_x += self.block_size

            rect_y += self.block_size
```

- there was a movement in development focus to implementing the bullets so that collisions could be detected
- once the bullets were implemented, barrier rects were given images
- in order to make as much use of the builtin `pygame.sprite.Sprite` class as possible (to avoid re-inventing the wheel and increase code quality & cleanliness), a separate `BarrierBlock` class was created (which inherited from `pygame.sprite.Sprite`), the `BarrierBlock` class tracked, size, health and image. From this class, an instance of the `Barrier` class could be aggregated, keeping track of the shape and aggregate sub_blocks
- The image attribute of `BarrierBlock` could be easily drawn to the screen using builtin pygame.draw methods
- `BarrierBlocks` had a method `take_damage()` which could be called by the bullet's collision detection methods, which updated the health attribute and the corresponding `BarrierBlock` image accordingly
- the last aspect of the barriers to be implemented was the sound effects for when the barriers collide with a bullet which was done using the pygame.mixer module, playing a sound whenever the barrier `take_damage()` method was called
```
class BarrierBlock(pygame.sprite.Sprite):

    def __init__(self, x, y):

        super().__init__()

        self.health = 5

        self.image = pygame.image.load(f"assets/barrierSprites/health{self.health}.png")

        self.size = block_size

        self.rect = pygame.Rect(x, y, self.size, self.size)

  

    def take_damage(self):
        
        self.health -= 1
        
        hit_sound.play()

  
        self.image = pygame.image.load(f"assets/barrierSprites/health{self.health}.png")


        if self.health == 0:

            self.kill()
```

- Finally, barriers were fully implemented into the main game, with intial setup
```
    # setting up barriers

    barrier_x = SCRN_WIDTH / 8

    barrier_y = SCRN_HEIGHT - 200

    barrier_list = []

    for i in range(4):

        barrier_list.append(Barrier(x=barrier_x, y=barrier_y))

        barrier_list[i].new_barrier_cluster()

        barrier_x += SCRN_WIDTH / 5
```

- then barriers have to be updated continuously within the game loop
```
        for b in barrier_list:

            b.draw_barrier(surface=screen)
```
### Final Barrier Design
- barriers can be implemented as 4 clusters of individual "barrier blocks"
-  barrier blocks can inherit from pygame-ce builtin sprite class
#### BarrierBlock class
**Attributes:**
- health = 5
- size = 25
- position (x,y)

 **methods & functions:**

`take_damage()`
- when a collision is detected with a barrier
- subtract barrier health by 1
- update image to match health
- destroy barrier if health is 0
#### Barrier class
**Attributes:**
- sub_blocks (ie instances of BarrierBlock that make up the full barrier) as a `pygame.sprite.Group()`
- anchor point (x,y coordinates to represent the bottom left corner of the barrier)
- shape (2d list of booleans)

 **methods & functions:**

`new_barrier_cluster`
- initialises a group of sub_blocks and links them to the barrier object, 
- iterates through shape array to arrange blocks into a barrier shape

# Testing

- In order to check that the barriers are fully functional, 3 conditions need to be fulfilled:

1. Are there 4 barriers?
2. Do the barriers have the correct shape?
3. Do barrier images update after colliding with the bullets?

## Are there 4 barriers?

within main.py, the following code is run
- to instantiate the barriers during game setup
```
    # setting up barriers

    barrier_x = SCRN_WIDTH / 8

    barrier_y = SCRN_HEIGHT - 200

    barrier_list = []

    for i in range(4):

        barrier_list.append(Barrier(x=barrier_x, y=barrier_y))

        barrier_list[i].new_barrier_cluster()

        barrier_x += SCRN_WIDTH / 5
```
- to continuously update the barriers
```
        for b in barrier_list:

            b.draw_barrier(surface=screen)
```

which successfully results in 4 barriers being drawn to the screen:
<img width="1471" height="418" alt="image" src="https://github.com/user-attachments/assets/05e196a9-c7a2-4dad-8a0c-ae9db7392a44" />

## Do the barriers have the correct shape?
- in barrier.py, the barrier has the following `shape` attribute
```
        self.shape = [

            [0, 1, 1, 1, 0],

            [1, 1, 1, 1, 1],

            [1, 0, 0, 0, 1],

        ]
```

in the main game, the barriers are output with the following shape, which matches the shape given in the array

<img width="399" height="336" alt="image" src="https://github.com/user-attachments/assets/5770d6a5-1099-47bb-ae44-0327a3ac066e" />

## Do barrier images update after colliding with the bullets?
- this test ties in with code from bullet.py, which is how collision detections are managed
- when a collision is detected, the  `take_damage()` method should be called to update the health and image
```
    def take_damage(self):

        self.health -= 1

        hit_sound.play()

        if self.health >= 1:

            self.image = pygame.image.load(

                f"assets/barrierSprites/health{self.health}.png"

            )

  

        elif self.health < 1:

            self.kill()
```
- once the barrier health reaches 0, barrier block should disappear
- also the fact that barrier blocks from the top *and* bottom half of the barrier degrade & update image show that the barriers interact with both invader and player bullets

<img width="955" height="385" alt="image" src="https://github.com/user-attachments/assets/b7a69c71-4d2b-4972-93d8-14b373e7db2b" />


