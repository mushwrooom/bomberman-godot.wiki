# Overview
![uml_diagram](uploads/02556ccd15b661143390c9ad2a55873f/uml_diagram.png)

# Plant UML source

```
@startuml
class Map {
    - tiles: Tile[] 
    - players: Player[]
    - monsters: Monster[]
    - boxes: Box[]
    - timer: Timer
    - createField(): void
    - setupPlayers(): void
    - setupMonsters(): void
    - shrink(): void
}

class PhysicsBody3D extends GodotEngine{
+ move_and_collide(): KinematicCollision3D
}

class CharacterBody3D extends PhysicsBody3D {
- velocity: Vector3
}

class StaticBody3D extends PhysicsBody3D {
- linear_velocity: Vector3
}

class GameObject extends StaticBody3D

class Tile {
    - type: TileType
    - content: GameObject
    + getType(): TileType
    + getContent(): GameObject
    + setType(type: TileType): void
    + setContent(content: GameObject): void
}

enum TileType {
    EMPTY
    WALL
}

class Box extends GameObject{
    - powerup: Generic_PowerUp
    + getPowerup(): Generic_PowerUp
    + setPowerup(powerup: Generic_PowerUp): void
}

class Powerup extends GameObject{
    - type: Generic_PowerUp
    + getType(): Generic_PowerUp
}

class Bomb extends GameObject{
    - timer: Timer
    - blastRange: int
    + explode(): void
}

class Wall extends StaticBody3D {
+ passable: bool
}

class Player extends CharacterBody3D{
    - playerId: int
    - bombs: Bomb[]
    - bombLimit: int
    - blastRange: int
    - controls: Map<Control, Key>
    - powerups: Generic_PowerUp[]
    + getBombs(): Bomb[]
    + getPosition(): Tile
    + getBombLimit(): int
    + getBlastRange(): int
    + move(direction: Direction): void
    + placeBomb(): void
    + placeObstacle(): void
    + customizeControls(layout: Map<Control, Key>): void
    + addPowerup(powerup: Generic_PowerUp): void
    + removePowerup(powerup: Generic_PowerUp): void
}

enum Control {
    MOVE_UP
    MOVE_DOWN
    MOVE_LEFT
    MOVE_RIGHT
    PLACE_BOMB
    PLACE_OBSTACLE
}

class Monster extends CharacterBody3D{
    - position: Tile
    - direction: Direction
    - timer: Timer
    + move(): void
}

class Timer {
    - duration: int
    + start(): void
    + stop(): void
}

class Game {
    - players: Player[]
    - maps: Map
    + startGame(): void
    + endGame(): void
}

class Input {
}

class GodotEngine {
    - scene: Spatial
    - physics: PhysicsServer
    - renderer: VisualServer
    - inputHandler: InputHandler
    - timer: Timer
    + createScene(): Spatial
    + createPhysics(): PhysicsServer
    + renderScene(): void
    + handleInput(input: Input): void
    + startTimer(duration: int): void
    + stopTimer(): void
}

class Generic_PowerUp{
+ duration: Int
+ is_cumulative: bool
}

class Number_PowerUp extends Generic_PowerUp {}
class Blast_PowerUp extends Generic_PowerUp {}
class Detonator_PowerUp extends Generic_PowerUp {}
class Roller_PowerUp extends Generic_PowerUp {}
class Invincibility_PowerUp extends Generic_PowerUp {}
class Ghost_PowerUp extends Generic_PowerUp {}
class Obstacle_PowerUp extends Generic_PowerUp {}

class Spatial {}
class PhysicsServer {}
class VisualServer {}
class InputHandler {}

Game -- Map
Map -- Tile : contains
Map -- Box : contains
Map -- Timer
Box "0..1" -right-> "1" Powerup : drops
Player -- "0.." Bomb : places
Bomb -- Timer : uses
Player -- Generic_PowerUp: pick_up
Monster -- Timer : uses
Game -- Player
@enduml
```