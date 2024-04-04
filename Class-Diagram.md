# Overview
![uml_diagram](http://www.plantuml.com/plantuml/png/lLTFJ-Cu5B_dKrYSoiumsXMtQbGDRHcc6g0LPPW3Yo8tVb0lZXtPJfS8pNTVEudxg4CZLcAN0qtUdz_x_-nyCPPgM-OYoGGrXinNVq5coUVF3o11Kp4QFVzAfB90h2g8kWy2GpAJv4mnPJyIs82kIAt_fuGd2v8POjVS42KXQO5ld9RInmwj9LpGWZmdnFqT4Si5c26vTZ-tTwGb5e9Me1rvKJ_SthNqN4bZQyP5_OISbNhoC6Frr98-a5G3PTNWS4WsYhD0L3ArF0TT_rUbZVWFO1kRnZE2-PQPEKGBNpa85gaPi6KH51ll9wgKTaYuT6aA56cr4jvxMdnktvRP6dBu-1sgqUtTAw1je6RGnewmaV1QS_cuTMkRwojQJQYnnrCIodEf61nFiHeBcZq2MsOW8SYqfKQPYHA26wvam-YYXGm5kRIEkFOJVJdHG56r2_gCeejrPNXcnefLVHh1Rgusa5B9qje11ZuFtxc4d5gURRMEfmb6jAQQPXPqP6BNSEZI3GYLSLiDGpCZqD9w6_qeNfgkZFKMIQDsHdDeejWg8L88x3ae_I8V6BX7LNKhx4SdO8GK1xyp9ItuVa5psEYJXkaGkso3x5SmOX_yt6rTGB7WHQ7-1bqM3i5l5fwb2q_uKRoOkKPYSBXFng3CFhJTUTYRhXQcnrrR5T3ZwxLZl-ReYsJagnxubHEoLrG-G3CURrjC1knugpY8C29HlzUlUVR8vSF0ewK6iY6v5uf6al1K2CMWcwIVL8Xz8JYzmidGbN36Lqe9L6isO52CP-pZTXSzx-pvsHGJuJTvlZB3EebkyIBjdEVSec0dZzZnlKisM6wAPZfbnEEZQ6OuBRJAm9W10s7fa31LkiWFe_F21J4uRFq831-2STGG2p92E1sLXJBSSYKzmyyr5ZyS7eCsm7tnnLs3xd4MzKfOd56d5O9cu5ryZJvV6Kip4UjGnlxTU6hmbj-W4_eIP9cJdN3R9NSnlpbDVopmUJh_UOblvwTVh_7jQdRshNbTd9zCJjFn_6ByudK-NbwVJCvFiQFRutTFIsCZjtN3glMFT3VtkCwznixn6fy5_T2u0lfdtrXLTArVK2xT5N3fLeS0g-HejECAsHxqfTOWhUl18LbQxSH3K9xYoE4rlhLWCrLTybilIY-qmrYPJ6amDTOE6-SvckEGaZXhVjj5sGJ9TgZTqppgsv0bLchQjCLi6o8tQLRcfN2CJLYWdVhIeX3LwVqzPBQzJf9m6qNN8XsGh5S3YtnPvYlGmTbGu3Y8KEi-Nnnc0rcVJU-AEFNjHwrwNp-lb13l7FfCRhZC-8eBRgit8FTNDy52zjWyMojZ_oTROUN_n-QmEnNhV8WaHqJI7CAkSKZO-j67NiJhFSLHXJAMPciksC2RH_e3s8QkGNeBddjxrp8AwgWsa7SZE9v6EnmF2Vo8E28cem9U4hIoT4S8OMUoA6tt4stdWsa9UWDwdz0DDoKLFJB1oZSgcNXD9gaFYACZlvd3Srl2n97SM_CzCgmlOevl0jb_8Y0LXNFKR76yvC7ldpxzSU288tBWViEbtHLEgy8aZQJNyOA_7THNh2urlg9xgQrL1rOQC4aajEMtx703YDM-W6HbBfBa7m00)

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

class StaticBody3D extends PhysicsBody3D {
}

abstract class GameObject extends StaticBody3D{
    {abstract} +destroy(): void
}

class Tile extends Area3D {
    - content: GameObject
    + getContent(): GameObject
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