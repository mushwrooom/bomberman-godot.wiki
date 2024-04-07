# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLTVJ-Cu47_lfx1uwjukgplnLg5gQSkorGAjACi-S2Xouw7ruTYHxVI8q7xtivDCtJebuYJkUA3np6_-ZyVs5sEfjaKcUgcWnf3PyYz8BJazNO44JSLm-FAh9vK5ObLEr2C21cGgoOLYoduYi05Taah-JmdF5YGpnAwv8Kf2hr5yvwIKFd7Q6i8LpSbBZxY_OsAv03CWj-xd_e4qn5pG4hGZpwkF-uU6dYbfRCMughu2PwcUlPgHUcv87qcYWRAo_s50Deep92gPM9w1hlwhmaRy5TZQfl4CDDymKwVHmbSEWaLY1coHes3j_LWLqWu8bovDI95MA-6zf_bfirgaQyZWqtSeX_SF1vGsWPf-4tjG6u7NcikdhLlRND_GSaoDFPaGBC-rOd0o2TMOq_G9s2852OXfIXqmOoK4Drp9cj7MXXb2N595NFaPV3dJG8DeM-bBWCxNfU6f6IbMTacWtKnj8A6I9PK337mUldC96RKytKgTJ8A1yPfgcbhG-oOYmzYb6n0gvROSO3C7HGlhRNHhGN3LvWZ2TA2DL4b7juCzZQ4jnpNRHtO0iAPc1x1KIeGcGiP10t73-2s47ku1qSrS_Gswo0Vamey9dYPpJ_YHxsoW6k4TEOmn0VEQjltcPc2iLcMxknirdGxRCeSERsyTkyFL1d1OoKxIicMd4qi7ipTKhg3Q4s-SHWRiQ2lOZtH4K3_CRtdwnEMgxxKb1j81UHIAHaXupeLYq4xcJof4Hn0VIUvGT2cWQJ0KRCOaYiPRwnEEeD125Nuw2Qdm0pnRca6LI3Tl0-sIPzm6O3kJk7cwPojQhWjdMgKCfqPURzqaroe5O_eCXAK3mbJX8lyG7nFJYSyZbpOmV0Z6KKCioC1mMY9pPRZbIdg67n6X_7Xcz9i0NuilxflW7cTHj-2yZ7ej5pG5x-8X-cnfB4r5B4CP-tSRMOEt_0OPx4oGHKRsmctcvTNixZpvCG_VazdFwx2wFFzw6rOtqujlzN9-UJO-JqQpgz7ESZPQt9wDByz3HpUdRhkberdOr2rKhNjJjtCVJWOliNUgraPUwD9OR_jNj-em1Bftlx4gRrk_ebowcz-2ovK0g-HmkESAsPxlXTOWhUj1Vufe1yUWFCMHSHbVLa8pbMtoM-z7EzAuhKogD9XArnuxxETe7sDAugnTq2pkRf0CgPWjB4PzvOtx5hF42athjfXkG-GcIOki48wnmG7QgY_DSr6UFpv2QfjR9C5BA3eHotWlEoL2aQ-BR0aQdSK2nq5WhRjySJfhbTNfzAuQ9xxzg5Nlw-UD4kATGv_A3PSfNtB1RVa6pTtLxM4XEsrUh9Mn_vCj7Fd_kJdiJiLQxu_UCP4q0vmrJbDe_UXz5_4wJ_4WGXbBqZKNhE_D1_eAR4tN8Bq5pxr_Q1WvTLIBvFq8JYRH30-7H7Wx71EJKW6x1AqitGC5jLEP5xRrCjj_9or0Rq2_1hhZfg2Y0uDMlb79n25ChpeWZe_zPCRlfeHkcVjLzRGPL1SnnpT8zi-9G0tWh94CUZpowFVFd_yuSiGXENA_UBrtXTCgDxqQwTWLyBUZwehLfiRNT8_QMdNA2WEc5u6s_8QDDu1Ox0j8LcIYzmy0)

# Plant UML source

```
@startuml
class Object <<general>>{}
note top of Object : In Godot, every class\nextends this one

class Vector3{}

class Map {
    - tiles: Tile[] 
    - players: Player[]
    - monsters: Monster[]
    - boxes: Box[]
    + _ready(): void
    + _on_timer_timeout(): void
    + getPlayers(): Player[]
    + createField(): void
    + setupPlayers(playerCount: int, playerControls: Map<ControlScheme,Key>[]): void
    + setupMonsters(monsterCount: int): void
    + shrink(): void
}

class RayCast3D extends Node3D{}

class PackedScene extends Object{}

class CollisionObject3D extends Node3D{
    + collision_layer: int
}

class Area3D extends CollisionObject3D{
}

class PhysicsBody3D extends CollisionObject3D{
    + move_and_collide(): KinematicCollision3D
}

class CharacterBody3D extends PhysicsBody3D {
    - velocity: Vector3
}

class StaticBody3D extends PhysicsBody3D {}

class Tile extends Area3D {
    - content: StaticBody3D
    + getContent(): StaticBody3D
    + hasContent(): bool
    + setContent(content: StaticBody3D): void
}

class Box extends StaticBody3D{
    - powerup: Generic_PowerUp
    + getPowerup(): Generic_PowerUp
    + setPowerup(powerup: Generic_PowerUp): void
    + destroy(): void
}

class Powerup extends StaticBody3D{
    - type: Generic_PowerUp
    + getType(): Generic_PowerUp
    + setType(type: Generic_PowerUp
}

class Bomb extends StaticBody3D{
    - blastRange: int
    + _on_timer_timeout(): void
    + setBlastRange(blastRange: int): void
    + startTicking(time_sec: float): void
    + explode(): void
}

class Wall extends StaticBody3D{
    + passable: bool
}

class Player extends CharacterBody3D,RayCast3D{
    - playerID: int
    - bombs: Bomb[]
    - bombLimit: int
    - blastRange: int
    - controls: Map<ControlScheme,Key>
    - powerUps: Generic_PowerUp[]
    + _physics_process(delta: double)
    + getPlayerID(): int
    + getBombs(): Bomb[]
    + getBombLimit(): int
    + getPosition(): Tile
    + setControls(control: Map<ControlScheme,Key>): void
    + setPlayerID(id: int): void
    + move(): void
    + placeBomb(): void
    + placeObstacle(): void
    + addPowerup(powerup: Generic_PowerUp): void
    + removePowerup(powerup: Generic_PowerUp): void
}

enum ControlScheme {
    MOVE_UP
    MOVE_DOWN
    MOVE_LEFT
    MOVE_RIGHT
    PLACE_BOMB
    PLACE_OBSTACLE
}

class Monster extends CharacterBody3D{
    - position: Tile
    + _on_timer_timeout(): void
    + move(): void
}

class Timer extends Node{
    {abstract} + _on_timer_timeout(): void
    + start(time_sec: float): void
    + stop(): void
}

class Main <<Singleton>> extends Node {
    + currentMap: String
    + map: Map
    + monsterCount: int
    + playerCount: int
    + playerControls: Map<ControlScheme,Key>[playerCount]
    + scores: int[playerCount][]
    + _process(delta: float): void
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
    +applyEffect(player : Player)
}
class Roller_PowerUp extends Generic_PowerUp {
    +applyEffect(player : Player)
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
+ {abstract} _physics_process(delta: double): void
+ add_child(Node): void
+ get_children(): Node[]
+ get_parent(): Node
}

class Node3D extends Node{
- position: Vector3
- scale: Vector3
- rotation: Vector3
}

class Input extends Object{}
class PhysicsServer extends Object{}
class VisualServer extends Object{}
class InputHandler extends Object{}

Main -- Map
Main -- Player
Map -- Tile : contains
Map -- Box : contains
Map -- Timer
Map -- Player
Box "0..1" --> "1" Powerup : drops
Player -- "0..*" Bomb
Player -- "0..*" Generic_PowerUp
Bomb -- Timer : uses
Generic_PowerUp -- Timer: uses
Monster -- Timer : uses
@enduml
```