# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/hLPRRzis57xNho3ov2rBiI5lmb0qlZGrQjT6x2OOYiAWfDEO6qKA8kN5C_hVToYHfcGgJGeuG63gNBvpF-GxfMcfgvn7AQTAaJajo24Y-7T5DEEWOhB6dozVYIKMdEwXHFAoFdpvQkcv54hNZ7bzyfn4FXcOeNmwaZJBeKHaysD9QGbKmti6F1ly4fETP9dbAD1LqLXJVInhB-1jIoR-EHA_HpR2vNQlMAg6CjjVZmayQH2P8hSoateY7fc0GtI9qUnWGqMsIINdB0C3yn5vETKi7HcQOb9SZptiQ4jBcg8VNU0JSuVeYko0ovJfVKpk8TMolFOWAstmNqJWw0ajDxr0D57QE48Qn5kQmoBv6_aMhsla41sSmdTocG4UvJxCcMa1tnRx0fgkMEF9bKyAHDTnos3DkIIFe8sS0NKwdZDgr90PAYghsBLdVVCo3gB7WrOS8AhSORXG9lFb-g_wz70pc_beiLEFoV9WBln2_WjbLQ0T452oTBCqXC-53shPI9YW-cMKbtaEhHlciuMnCBtk-ce5w45f0e5MClBaH_3X92Uef--eU4IxJDXg8aJ1PGPX20-KyzxU96OG2nIX2KUeH4hkjPfzOFM2wJjqbjKqyuwWUnYGYkkuS1zvsepbJ7l1C0xVwANaPi_HuizHy_KR-GZxjyveaq8L9DMOStatvd5ZUJzyyoYccHHkNjegrad3CWvvpj7JBijiiK76IaWDOap6xjZjBinI2WPzq4DV94hJbCC9BwsKbZdx3sm6r01JBIlTavQk8isod-lz4amOhzLnesuzi9C-NznFDf-N_ZnUF7poNxF9-xN_kflUVcW-bxERqMGpNCo7hS_5SBM-6SqclXVj1VHYCzhA-heYiQyw_QFb2XfEK2r1d9ciAca3w1kXlkIFYeucYn3BJ3Wvl7JNqwBf_pQyqJmnWTamrD3AL1IL9WTFyDUljwvI412JLO7XKEvSQYx3sDsAAoXtnyrJea4eJTBkcQeexp2PiVc1YemRWMdhwzbysqV9oZXYWl2kUARrmx13bowjImwXdPnjRRpsOr3xPftoKiVKrYuDEeKDQza8MNhu4ZWT6BDSFU9KQFncQfDMUSMHk7CRj_q-8BGe-7xoxHkaUj0q1t7D4TJuKvKdK3fpTZW2DyoI_n4guZLmzOux6zeOj1HKorVvHru5UISvXpFYJSMEYPGbZ3EzFn_ixLOgVJuuTpsS0z52sYaZ1skZErUUx6UyJVM3tL2ZUgDTNTNh2l_DiNxEnlLLJfbGZepllf1gzu7XNVp-viqV5qXxIoxmrxszOfALib1H4mYoQy5VB-ghFQ06BoqZTRI3O9K25Pq87VcMRM-SKCt6sXYDtc4bgfp_3m00)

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

abstract class GameObject extends StaticBody3D{
{abstract} +destroy(): void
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
}

class Box extends GameObject{
    - powerup: Generic_PowerUp
    + getPowerup(): Generic_PowerUp
    + setPowerup(powerup: Generic_PowerUp): void
    + destroy(): void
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
    - powerUps: Generic_PowerUp[]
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

abstract class Generic_PowerUp{
+ duration: Int
+ is_cumulative: bool
{abstract} + applyEffect(player : Player): void
}

class Number_PowerUp extends Generic_PowerUp {
+applyEffect(player : Player)
}
class Blast_PowerUp extends Generic_PowerUp {
+applyEffect(player : Player)
}
class Detonator_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
}
class Roller_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
}
class Invincibility_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
}
class Ghost_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
}
class Obstacle_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
}

class Spatial {}
class PhysicsServer {}
class VisualServer {}
class InputHandler {}

Game -- Map
Map -- Tile : contains
Map -- Box : contains
Map -- Timer
Box "0..1" --> "1" Powerup : drops
Player -- "0..*" Bomb
Player -- "0..*" Generic_PowerUp
Bomb -- Timer : uses
Generic_PowerUp -- Timer: uses
Monster -- Timer : uses
Game -- Player
@enduml
```