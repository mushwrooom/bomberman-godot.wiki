# Overview
![uml_diagram](uploads/0bc15d252feaae7b7eea04545f2988f6/uml_diagram.png)

<details><summary>Plant UML source</summary>
@startuml
class GameField {
    - tiles: Tile[] 
    - players: Player[]
    - monsters: Monster[]
    - createField(): void
    - setupPlayers(): void
    - setupMonsters(): void
}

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
    PLAYER
    BOX
    BOMB
    MONSTER
    POWER_UP
}

class Box {
    - powerup: Powerup
    + getPowerup(): Powerup
    + setPowerup(powerup: Powerup): void
}

class Powerup {
    - type: PowerupType
    + getType(): PowerupType
}

enum PowerupType {
    BOMB_NUMBER
    BLAST_RANGE
    DETONATOR
    ROLLER_SKATE
    INVINCIBILITY
    GHOST
    OBSTACLE
}

class Bomb {
    - timer: Timer
    - blastRange: int
    - position: Tile
    + explode(): void
}

class Player {
    - playerId: int
    - bombs: Bomb[]
    - position: Tile
    - bombLimit: int
    - blastRange: int
    - controls: Map<Control, Key>
    - powerups: Powerup[]
    + getBombs(): Bomb[]
    + getPosition(): Tile
    + getBombLimit(): int
    + getBlastRange(): int
    + move(direction: Direction): void
    + placeBomb(): void
    + placeObstacle(): void
    + customizeControls(layout: Map<Control, Key>): void
    + getPowerups(): Powerup[]
    + addPowerup(powerup: Powerup): void
    + removePowerup(powerup: Powerup): void
}

enum Control {
    MOVE_UP
    MOVE_DOWN
    MOVE_LEFT
    MOVE_RIGHT
    PLACE_BOMB
    PLACE_OBSTACLE
}

class Monster {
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
    - currentPlayer: Player
    - players: Player[]
    - monsters: Monster[]
    - gameField: GameField
    - godotEngine: GodotEngine
    + startGame(): void
    + endGame(): void
    + handleInput(player: Player, input: Input): void
}

enum Input {
    UP
    DOWN
    LEFT
    RIGHT
    ACTION
    ACTION_2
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

class Spatial {}
class PhysicsServer {}
class VisualServer {}
class InputHandler {}

Game --> GameField
GameField -- Tile : contains
Tile -- Box : is_a
Tile -- Player : is_a
Tile -- Monster : is_a
Tile -- Bomb : is_a
Tile -- Powerup : is_a
Box "0..1" -right-> "1" Powerup : drops
Player --> "0.." Bomb : places
Bomb --> Timer : uses
Bomb --> Monster : explodes
Bomb --> Player : explodes
Bomb --> Box : explodes
Player -- Powerup : pick_up
Monster --> Timer : uses
Game -l-> GodotEngine : uses
@enduml
</details>