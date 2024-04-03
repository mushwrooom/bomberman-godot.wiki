# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLXVRzis47_tfo3ovAvDiI5lHc6qjjFKQ18RSPe-P850YvUO2qKAuicB4FIxZvH4tqmvGePrwqCitf_V_RdZaUn7Yxp0CbE3L75hsMBz1wJ8Fdnu00q5L-Fnyu-1DWWCJSxCVH0OiRbcPqOOVCTW2qN5QltVDJmXQ64PRgHbHiEW1RvnMgOuSMWjuOBdx7d0tBzZXbA17R5hztDxnrfYhdW5XIClwu_RkvQU6MsnPbpKNyHPcoSFCp5FBUajImhWeXg-6R6jaI8GZKvGPb3KVqs94Vy1iB5f7IEO3uYfGqJuB469OSRp9SVDYAsmaFfX7yK2bdd0QOAPcbBZY4djiXOe6WkZV30y_z2ktds5QdnxTm2kZTWEsoGGO2IySVuyxiBQ9VsALrDkyMJ6GfqkZO2J6PLboTD74AiKD0IPjkOaCpLAIIkDRXXTj92g89VKiTP-3iZIfh8ojHCZAaA8iGaiCrj8k1P9ZIh01_TLQiWuodIdTJ8Z0zCDBtYAK4GczWs77jo2Cgd4QXHQbO1Mw6tqetXflhReBR96xOndq4InKoAa4DXpKFh1tWfmdwRgbirlZ0WZyZur6i6t0XcbPhwkSl2W7iP_4sVQg7bcHz6sYkZ-a6xKPmHnm8Cu3hypTs6GM8WXDtz2KUOEmSyUcIPBJ_YMaxlBHiAxUrZ6ainBQFi1l9Zo5gR7NP-N3dgSzAu09SDawnxujHF2AwuVeDathnjT5d2oKnn6696ed_pNCdrqasleqH8BwOZTAyCZINZAbH7GJT9thjJ14DwotF7vMZd3QsCKgJG3CIZ5U_JTRa0zxvq2ynabmS_vR6r7TGBTM2RQkSmaac0tXxHNkZEN-Q4RZ3QriftgqRcIDzi_oGkJWhL30GhvY0bJkg3Vn0V9VEQJ9pKImtjl7JM4GOmGIKTbQQn4QNJOorJpS8mCszYwnqdS9kIO555pX6aRjLQkU0hUkKFqnTeYJrMimuNuP_kn06_v5JgX4K6N6Mi3RQVXnUBcDFcsfE_PulibhSvFFr_Jwcf-zgLPBiy_JK-JoU9YyhVbOhAw_ZGzFwK6Re_W5pgO-hQj5LMgV_TIrhlJtsli7R7nqT4FJRkzVvjRD7dN-WMNsjq7LsvAA42Zn-CzLzZki2-B0ZIwlWlNeH2KfpXoMCOt5sgZwZ2v_vf4UXWsaKrD0RP6sMFJxersRKX6d2y_qg8yWXPxrEwn7_Mg7uQYB7ZJ37EDRYrjafPPgHnn6oRaNZLvdglgzFuUKcolZYnSH8DXac-ywfMcSbwMsHgAu5mePUmqSrxt-U3m6hZwiFbfQ3FVO1pDg_nZhuAyCah1JyIRwwtKgLnB9R7wzx0zfIERPnjZyN-o5GRvVsoE-j68paDZSCmqpo3C4OT4pHwzw29UxwbCAbo89Dr89ORUFD4V01jw0TfRyDpRkvQHSqV5GDwFu6GMpMSw0EWzSSnioXKSU63CTLvYzxcrzqvQGR65uYMX6sbBhdfaWfKlN0jrI6PG3_hZOpzXmtTRBhVC_Qf-Xepg-vFZsq3sjtgYad0MD1NSumxBIn_z-lxzRqTEQioEt6-uQxj25IQtWqRIWtZ1NuxgArAN6j-ilTJEiWChBTX19BJZj-nmciTg7q4B_xyYVm40)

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
    + createField(mapPath: String): void
    + setupPlayers(playerCount: int, playerControls: Map<Control,Key>[]): void
    + setupMonsters(monsterCount: int): void
    + shrink(): void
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
    - blastRange: int
    + _on_timer_timeout(): void
    + setBlastRange(blastRange: int): void
    + startTicking(time_sec: float): void
    + explode(): void
}

class Wall extends GameObject{
+ passable: bool
}

class Player extends CharacterBody3D,RayCast3D{
    - playerID: int
    - bombs: Bomb[]
    - bombLimit: int
    - blastRange: int
    - controls: Map<Control, Key>
    - powerUps: Generic_PowerUp[]
    + _physics_process(delta: double)
    + getPlayerID(): int
    + getBombs(): Bomb[]
    + getBombLimit(): int
    + getPosition(): Tile
    + setControls(control: Map<Control,Key>): void
    + setPlayerID(id: int): void
    + move(): void
    + placeBomb(): void
    + placeObstacle(): void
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
    + playerControls: Map<Control,Key>[playerCount]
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
+ {abstract} _physics_process(delta: double): void
+ add_child(Node): void
+ get_children(): Node[]
+ get_parent(): Node
}

class Node3D extends Node{
- position: Vector3
- scale: Vector3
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
Map -left- Player
Box "0..1" --> "1" Powerup : drops
Player -- "0..*" Bomb
Player -- "0..*" Generic_PowerUp
Bomb -- Timer : uses
Generic_PowerUp -- Timer: uses
Monster -- Timer : uses
@enduml

```