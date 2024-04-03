# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLTVJniv47_VJs7nb3kQwawyhIhKab2A2WqYb3vmA7BM0_7LQrksDsKlwdS_UzVEPDa5UhhUzQ6nvyzlVXwFPuUtrb7Zgb9aXQ3MajdoJoWSUVFc7YGOAWuFDzypgHmGfpHHTyaW9wUId2Yct2i2Qp0rQVp_aF3WG39Bt8fReYHa4VZQUobpuD6Yu9ng7sREvRq0fwGFb17_RqoAoXYGpkjpSa6Bhy3c1KY8MiS5s9nS-P-RMnA5Mj0QZFNspUBcDifB9Qrh5EVD2ZLBzH1WZjJ3LkHu2IOW-vz6j4yikCcMpMY7J4vAgd_9oLfnbcWRe0xUSn1irDLub4gtpEoGAdBhwLQ6owzRuJPnbxIUKEiEfYJb-fDYS335rEuGJJRntj1ceeJWbYlPAlfesJufaisY8PyJBbs6KLQrvOKzKgn6xpvk02hL6XPKiaM3o20SwYENK5B7Ywt7mHJ19ojgQE70TE0V1zraOx86eGhkwZoL68BCNS1_4K5u9jGi1e7eqhf0XBI89xI4zc09hnDaassImtUopy0lLTs_mL2yW_va-mQKz5gNxmIC9NaFxghM4403J5YZPjAwUMNVqKP7v_z3tyGjsY3408FUEVphsHu3pT8PjFe6fj8U8RGINYmkWk2pHheNhKMWEsnZqUOfjEu1danvX7c6RiXB3xsNz9x1JZBAvJ1yhxka7kJzt2MLzz2yh1WB7hHG3Ff7-4A560omJxJNqwNmE4kb1BgqJISwzHvLelQDoucgf4CMdfi_ZSsRG_a6YR8pNd8q73W4rgzH8ZHUgjzCsjqhyX7gGwoEa3_RosW8bv8UmlksY3omSYntNCdq33ekBScW2eHGisNQLONcD6BSG14GSp9DosvfQK4B2EYZ0VbiQHqj13pI5PLrgkH_GSo07GbQgyeDfANhI1dxPuLl81pZHH-iAP1LIIA3s7REPzV7YyyNk9xEldp2tTdn-olSNPwUV6Yt5sVl9iUBezdvqSvsTZI_UZSvEyPQZ5-vbufHnvl5U_N2eTiPUbTueKDDjyJepIw5P9MXBJWMHJCMRK6IJEa-xZdbiZl8TBwaPFFIZ49r-qns8uVd_IYwH-n81pvEtSiEZG6FTYgTttExAAgo4bwuZjsYyyaYL6jH7z_TGU56BMEI6AV0QD-oUjOQy_IfAfTW4hcOenvfuba_ny7ZjN3DQ_vfQDDmSzIf7-97VWZoKWa1Fn7lLAwvBFYI2-xgVm-BL_TCp9ELikv_YfLQw7yS3kjHiTvqd8s9f2NaPEwCVyyUQQVO5mOemz6YgzFjLBdGHXLWxOYfQYc0C12EeWTbR56ik62Z41tbz-1QkG4P0WJjpMrKQEgbBecx1tWqjcyoRA0unew9BQY0WG7vLEhAzVz4m8OvgCFPVmvc3UOfesjkAogUj4467wXaOiWcQvhhU1pQOrh7c_HRxNVjB9qt0uVNsoJsesbV6hyIGRVts-lNl-zvsI7PyxzfFCm9CqhRh8tXrOtXhtlD0DAJzeR1OBMDuy4g2pRh6Y6Fg8xVnPxRMv2iAiNV)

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

class Main <<Singleton>> extends Node {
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