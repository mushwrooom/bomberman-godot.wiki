## Requirement Analysis


**Functional Requirements**

Developmental requirement:
- Game engine with 3D capabilities

Gameplay mechanics:
- Players can move their character using keyboard layout
- Players can place bombs/powerups using a key
- Bombs have countdown after placing, resulting in an explosion
- Secondary key for power-ups(Obstacle power-up)
- All the key layouts must be customizable(Keep in mind 2 player)

Level design:
- Indestructible walls and destructible boxes(impassable walls)
- Map choices

Bomb mechanics:
- Explode onto 4 direction
- Blast direction is determined by power up(default 1)
- Bomb count vice versa
- Blast affects other bombs, players, monsters, and boxes

Power-up mechanics:
- Blasted boxes may drop them(random generator)
- Detonator. Which changes the bomb behavior and bomb placement logic
- Roller skate. Change the speed property of the player. 1 time use(bool)
- Invincibility. New character state and graphic indicators for the duration and the expiration. Player don't die during the power-up
- Ghost. Another character state with separate graphic indicators. Layer separation/property for passable objects.
- Obstacle. Extra function utilizing a new key layout.
Monster mechanics:
- Collision with player's character results in death.
- It moves according to its own logic. Including random movements(Random generator)

**Non-functional requirements**
- Open source assets must be used
- Documentation is required as we go

## Planning references
- [Use case diagram](Use-case-diagram)
- [User stories](User-stories)
- [Class diagram](Class-diagram)
- [UI Plan](UI-Plan)
