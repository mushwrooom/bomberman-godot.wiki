# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLTVJniv47_VJs7nb3kQwawyhH1gIIX51O88fGySMZdhWVZgjItRcx8NzRkVlMl7sNY1dgvtVMZi-VERdyVZsU6TDbYPkc9PoR3MQBRu4qg33WyVWOF2xEXe_JtZmW0oGYBn40noTCRHgI32l46m0jMWrlyF3ay6ED78BAb6WaFcWM-jbr075iqBBh2qOUQKFp8mWjj06RB_ngYibG9kh3v7LxZy2cHU0WUlDPI1pj6D_RcxHrue6Mv0QMlVBkxklRmIN9jMST6kecOXdXpCiNZQY0ojG3ba-zEAzf46Czcm6MsHoL65vIyvMWbA0cq5sC072eoC-XgBKikEcHvIUMw9Rgae_xeHRX9tZPi9rkPWYaAkBmM1WsbCxHRHOEFlBTfC16DKKy4xHOgMxQCos1Gj-HnHRh8OPTbeMkfZGPhedU8we4gieC2S52qY0NUeJvH3XGqjDnu7qmW-MMA5ImEg1xyRT9sDqGgOAAbfyb1Y4MHk7Fwh2CmomQeO1C8BRHmHr26UuWgwWmMyNf1rjWuEtz4-0RiKJNg3hdW7_T7c3GXkjIRV2kXByX7CJIF1WJeOjuwQIUTcbQcZzex6_XTz0pTl4o4662JdiAzdSune5iuWnJTGjRG8hfNGihXoWiyoqhtgB1pTOHiTRPv3wn_WsPHxc1Vekhmaw4dI4uEjP5IBGVYqkuGUPFtCDUQFqBui7mkU91C4qYDymOmD1jX7qkhnWbcSXH0ikdHDnpibZofG-qRvHDJSH1QMcpsDpjj3sGOPPUUqej5mu12nVfLWhl5YUJZfTc_G9sYEOdMu_EaaeovSIBeBRzjYv14hHrD31G_FOCiba7GgHoXgDapxAjUSHeGgA1rYZgPXsIyjoN093dqq89yjjC4bWnrTMMiZAleN-0pe4SEDgCr0MlgEc91_LlWAt35UzOar1Roka6VWsyx5xFQa-7mLrzFPbykuEp_vS1DtrsUd7xljrVdxoKbnFBiutjhEZkStxoVd9x4M_LVkjMAK_cRZlLhXqEqClQjueKDDjuhHsrq8IMg5E_1O5ErO540sCY5Jt0jCUN-GsVcIelLhKmgMtKFPZkqU-4vyYzcJff-ddUjshI4UxemRkwUwAEkgPbQuylsYzz52M4hMd3myG6b67MCK68V0qRvZzQ9rpDHbNIr01N8-ImbfP5c_nC7YTN3jU_vfQ5DtTzY87-A7VWZoMZ06Fn7lZAyeB-c2CcgQVmyRh-w5cATBeSt_52iqqVyuNAn7GPBvE1iZZYl8qTme-w8jqbQn5memYSD5NoUxkRAGIfIWzOY8Ui404M06HmzCI54kAICZ5ptA7y5qSWNS1N3QktklaDXAJH3t3x0pkA-ps4BZ83j6kiGC1aRaCovha_wH45lce2vE_tDGAr3F6TrINMFsWarWy15pmePiihQzZiUkFOQrlqcxbNRNJTDvEt9OlGvYEvocKl-TSBgztzw-_NtFoexGdlqD0sAEY19IPrqCgsuDVzrhHv14ceo3pceJnuBL6dJMDueylDf_6HEtTy19NR6_0G00)

# Plant UML source

```
@startuml
class Object <<general>>{}
note top of Object : In Godot, every class\nextends this one

class Vector3{}

class Map <<Singleton>>{
    - currentMap: PackedScene
    - tiles: Tile[] 
    - players: Player[]
    - monsters: Monster[]
    - boxes: Box[]
    - timer: Timer
    + setCurrentMap(PackedScene: map): void
    - createField(): void
    - setupPlayers(): void
    - setupMonsters(): void
    - shrink(): void
}

class RayCast3D extends Node3D{}

class PackedScene extends Object{}

class CollisionObject3D extends Node3D{
+ collision_layer: int
}

class PhysicsBody3D extends CollisionObject3D{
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

class Tile extends StaticBody3D {
    - content: GameObject
    + getType(): TileType
    + getContent(): GameObject
    + setType(type: TileType): void
    + setContent(content: GameObject): void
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

class Wall extends GameObject{
+ passable: bool
}

class Player extends CharacterBody3D{
    - winCount: int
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

class Timer extends Time{
    - duration: int
    + start(): void
    + stop(): void
}

class Main <<Singleton>> extends Node3D {
    - players: Player[]
    - maps: Map
    + startGame(): void
    + endGame(): void
}

abstract class Generic_PowerUp{
+ duration: Int
+ is_cumulative: bool
{abstract} + applyEffect(player : Player): void
{abstract} + endEffect(player : Player): void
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
+ endEffect(player : Player)
}
class Ghost_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
+ endEffect(player : Player)
}
class Obstacle_PowerUp extends Generic_PowerUp {
+ applyEffect(player : Player)
+ endEffect(player : Player)
}

class Node extends Object{
- name: String
+ {abstract} _ready(): void
+ {abstract} _physics_process(double delta): void
+ add_child(Node): void
+ get_children(): Node[]
+ get_parent(): Node
}

class Node3D extends Node{
- position: Vector3
- scale: Vector3
}

class Input extends Object{}
class Time extends Object{}
class PhysicsServer extends Object{}
class VisualServer extends Object{}
class InputHandler extends Object{}

Main -- Map
Main -- Player
Map -- Tile : contains
Map -- Box : contains
Map -- Timer
Box "0..1" --> "1" Powerup : drops
Player -- "0..*" Bomb
Player -- "0..*" Generic_PowerUp
Bomb -- Timer : uses
Generic_PowerUp -- Timer: uses
Monster -- Timer : uses
@enduml
```