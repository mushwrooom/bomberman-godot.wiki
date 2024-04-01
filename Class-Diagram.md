# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLPVRzis47_tfo3ov2rDiI5lGX6q_jFKQ1mRIPe-T8L1YPUOAqKI9EL6C_BTHugYAPjAqc7TyX2Bz-TtlpiUZtoh3LQcAjbWK32iDLhaVq9Xq9itzy11ONPsjdqSS6406I6Hk0i66PfnT2w8CAyGR43LgF7_WyE30KuqCckgaU0GWETOekq0sRyJL5HA0JTMbA4bBhu1kIvik5PhA0ETeHlxy-KhQeMIuHgKjlRDnvUlhRmKN9j6CM--eYON3mvc91w2o2ANe1oo_GbK5603xoamClmbGnj1IQlHO2hfe-a-bO-NwjQAycyxuMF8_mhNOwpDwGI52bqA0gUJRR3eLYBOjDNksAnhJGiz4gHEaGR7jXmRM65ELeLWZ19mF3vI3YKsj1WxcQQ2dquYh_4QArmOK7kOXv6sWnEq0IOAQkeCtLfEGfr6a6lZy5z4O9O9LgjU89nhuuWWZtYEI_391xnk49lhDZWyecC2zbFKQT5T3_NwnrOKt6fDrWdOQ8xHFPYRMZOLT33kEsh6tiqgKqVTEXhxB_gstA9DWEXXaEHXcpYaqJ4BEKZn7LGbBO8xixHOBPtWaunqbzx2qUstqT7cARJz19uiUGlp35rNbmGzANfYq2b6cJy7dnxotFgPAyplRLpAmpx1WsI2G9h2PynORu1Z9AqUvypYv4AmwEBdH70wF5I1sdVAnwBY9hAmt6msEckIYgFBBYveIODXRnAnVvLWRlvX-MRiLw_GHwZFGdVu-kcaeYvSABeBRoTPv14xHrD31G_7eECII3fL8EGrEwPTbHzEGq8L50unGvFmkTzQak427FgmHxx8jS45WmDTKMaZIleNj1NGGuPhKPcUikmxOaB-MUChS6cyw1Dx2dXLefP1EtRcYzlfwjCoVayMdo_ZwcBw_YQkhcRd7_noUV5kF5sD5lDHPxaONT-y6rzCOo_wY-d5PfJjpiPzjSA-tUa_Ls53-uPk6QCtgn2IL0fxyDWKpGDa1n9aGgQuSqpvmPM7jYyz3x3qHwCRpHtfWuWMiojDBwJ33NR38AOpuyQkgLuLLLanAzo42T6zfX2MajNJkpiepD0pHe5n21pjFQj-wwGsbrMPWmhaGfKEIIFB-ZaE5i_3DIVufw5Dm0YEZVWXVkY78Ay4O_0JyMPyGtb1SygegVyzRBfrFJ7FrqAR_obM69l_UJWVBnpF42LUe9t-NYd09BuWzdNIFnvNKea2j1uIKUKC405cSDBzCouhaxwPupZgrSNdz3Me3QYdZ6wfhZ1xnYOm-80vONqsWsPqdPmqWoXy-vhPfRGh_rBDcklSwdKGkuTVAlKpsEcEVdlz-lSZApj3H_OtFBuoH9IGUk1ZM7LZ-EjHSxqdqkIfvQnsSInOfK4F3ens-bOTRfr3jxV0ILMolm40)

# Plant UML source

```
@startuml

class Object <<general>>{}
note top of Object : In Godot, every class\nextends this one

class Map {
    - currentMap: PackedScene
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

class RayCast3D extends Node3D{}

class PackedScene extends Object{}

class PhysicsBody3D extends Node3D{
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

class Main extends Node3D {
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

class Node3D extends Object{
+ {abstract} _ready(): void
+ {abstract} _physics_process(double delta): void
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