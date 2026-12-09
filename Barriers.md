# Requirements & logic

## Requirements
According to the assignment brief:

>The four green barriers should diminish every time they are shot by both the invaders and the defender/player.

# Development Process
## Implementation
I initially struggled with deciding how to go about implementing the barriers in the first place as I had 2 ideas:
1. use static images that change when the barriers detect a collision the disappear when barrier health reaches 0
2. let a section of the barrier degrade/ disappear within a certain radius from where the bullet collided with the barrier

I felt that the most appropriate way to implement the barriers would be using option 1 for 3 reasons. This appeared to be the method used in reference materials/ existing solutions  (linked in [[assignment overview](https://github.com/Aiii-1111/com4023-pr1/wiki/Barriers/_edit#Assignment-overview)](#Assignment-overview)). There were also time constraints caused by delays in ensuring that the bullet collision detection was fully functional. I also felt that drawing out sprite images for the barriers would have an equally positive impact on the game's aesthetics as option 2

several issues were opened on GitHub as part of the add-barriers milestone, to help keep track of general development progress

## Class Design
- barriers are implemented as 4 clusters of individual "barrier blocks"
- barrier blocks inherit from pygame-ce builtin sprite class
### BarrierBlock class
**Attributes:**
- health is initially set to 5.
- size is set to a constant value of 25
- position (x, y co-ordinates)

```
self.health = 5
self.image = pygame.image.load(f"assets/barrierSprites/health{self.health}.png")
self.size = block_size
self.rect = pygame.Rect(x, y, self.size, self.size)
```

 **methods & functions:**

`take_damage()`
- when a collision is detected with a barrier, subtract 1 from barrier health 
- the image is updated to match health
- BarrierBlock is destroyed when health reaches 0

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

### Barrier class
**Attributes:**
- sub_blocks are implemented as a `pygame.sprite.Group()`, containing instances of BarrierBlock that make up the full barrier)
- the anchor point is a pair of x,y coordinates to represent the bottom left corner of the barrier. These properties are encapsulated to avoid being changed when used in the `new_barrier_cluster()` method
- the shape attribute is a 2d list of booleans to determine if a barrier block should be instantiated at a certain position relative to the anchor point
```
self.__x_anchor = x
self.__y_anchor = y
self.shape = [

            [0, 1, 1, 1, 0],

            [1, 1, 1, 1, 1],

            [1, 0, 0, 0, 1],

        ]
self.sub_blocks = pygame.sprite.Group()
```

 **methods & functions:**
 
`new_barrier_cluster`
- initialises a group of sub_blocks and links them to the barrier object, 
- iterates through shape array to arrange blocks into a barrier shape by instantiating BarrierBlocks that contain `pygame.Rect()`s with the correct x, y position co-ordinates

```
    def new_barrier_cluster(self):

        rect_y = self.get_y()

        for y in range(len(self.shape)):

            rect_x = self.get_x()

            for x in range(len(self.shape[y])):

                if self.shape[y][x]:

                    new_block = BarrierBlock(rect_x, rect_y)

                    self.sub_blocks.add(new_block)

                rect_x += block_size

  

            rect_y += block_size
```

`draw_barrier`
- iterates through the list of sub_blocks and uses pygame builtin `blit` method to draw them to the screen

```
for block in self.sub_blocks:

            surface.blit(block.image, block.rect)
```