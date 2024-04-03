# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLTVJniv47_Ffx1uIW-exiHRXAAMXDAe_464qWSEHSvw8BvwxPNjpR52_Uuttbtl9BjBnEbwvO7Oy-StCvxnUFQ3yzpwF5M3H77dsDNoBqWyEpv-0WsMg_7uvST06m_CcuoPnoWmOZFDpemm_e316cp1Ilq_DJnxqC8nlvAE6Gs36lWEjOmzGhIQSC4pzZ9W-7V8l5JWHkmMV-uVM4tC52_08lcwNDm_rFJKQETBnaMv8ixIF0UO4_FSaBnCmGPa_2b9-snXWOjY-6x4raQAclW4lZBZa44MAsQ26Xu-IL1YcF8C-JpvpiKy0GtRC0vydaMWAe29oRKVCQdnf295UsjK281dn_Nku0iKu_k77hWwIZUi0oT04WwXkfML-diJLtFGDxoOSEUFfYpcvj88E9fIAa8uK8KJPUeyayp4A2MTDBfYTD7YMKMvHHbhwUU0BAqA9nDtOaH125ti29QQDIou5eiILK08xelKa78laqRhQ4e69YjkUUB1jani6uvrjmPb4kcBKInF0fhxO6CtIf3cI-U3HLQfdV4KgYWQ9KAAWRr4fHziNm0kJT5DMxWCVHZaVMAqXr0AP9Ig-RR88806cB0cpgHIGsPNqTMA7l-HRgSe8qIF1vquy3OsOP1OZ24pVuFDCqG8_KOcY-j0-9fjNCjA8hZRB-D8vZMqxG1UFV8QPeUxuLmww9r3xmXi74Qwx8NlTglOqr3Ftt3z1DLLgcp1SwQCW6u8txXIlGRsMOPylbI8ipH6aKhLhg9I-mOTDEtZPQilpwRa3tg9SRbH6HvsJQATorHw4ko6GvNSxOWijCHej3f9rpdRfaalikfoBZ9h4d1kA41vFcB2v1ZqktQVdqtny88Bn0ZUkq2DOL09EkcbqV4-KU75LZwi8-Ysz9WXQcX38Iqa0M_4fd6vBPOfda3mOjYbOqQTvuc25eyByU-kWONWpLjri5n0vochOwkRqCNLtUdYwpMjfrVVBcbtVlhfbdOtixFFrVRw_EFaT75oTN6oiRqwcTz-d9oVKcNMBzyhfKa5MQU7aeF4laFkksMKbxuMd9BrSXTDYjpo2fmgg9oa6f18CraNzu9BZIFMNEed1TxeyNZhCMNDMvfR2zfZIOqst-ZeSo0ZBsxRqm7LJD5FtZsAREWzn6WIOy6LA5jikeEjk_Ue3ASfXKu96rExV37wBMhdQMqNPcXfb8QPzhYNRf7aQQwGk8vzRlEnPJpBL77w-0Y9hySp5gUzQ9ZaAwzsIbDEB_Dq2JOw5_FPTfgXrxjyGBpweGXzygUXJKELSM_Uv1zx4-IDKGf-8jvChwLEv58gwOl_3akfss7pR6MS_qMsOjV-dyrHFHhH6UO7Xqpp54PixYts7aIYOczz5hLuEzzMKk52B9ALL68Op1Fz2Nn5jw23XS2zVwWP6KUgZ-Jj25gV6HW1TViuioFD9Ln1pn0_qrdkkvyqrDrVuSL1Vmvs3VOreJlfSgvso4GFFdCjL9_Ce7m93Wz3zuthEfMupN1NVGQCoWa9-IwImrJTfM98KLF1es-mWlJUx-_V_x67KcEsXxznriKaMfEvGIM9x5Bmjxro2EfGEvDja6ei8rZkm0rQGWs_PiTdlQts0RJ8KpNu1m00)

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
    - timer: Timer
    + _ready(): void
    + getPlayers(): Player[]
    + createField(map: PackadScene): void
    + setupPlayers(playerCount: int, playerControls: Map<Control,Key>[]): void
    + setupMonsters(monsterCount: int): void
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
    + getPosition(): Tile
    + setControls(control: Map<Control,Key>): void
    + move(direction: Direction): void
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
    + currentMap: PackedScene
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
class Time extends Object{}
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