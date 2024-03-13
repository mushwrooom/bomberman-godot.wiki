| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to choose which map to play |  |
| 1 | **_GIVEN_** | we select settings |
|  | **_WHEN_** | we choose between 3 maps |
|  | **_THEN_** | the game adds the chosen map |
| 2 | **_GIVEN_** | we select settings |
|  | **_WHEN_** | we dont explicitly choose between 3 maps |
|  | **_THEN_** | the game uses the default map |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to choose which key layouts to use |  |
| 1 | **_GIVEN_** | we select settings |
|  | **_WHEN_** | each player chooses which key layouts to use |
|  | **_THEN_** | the game adds the key layouts correspondingly |
| 2 | **_GIVEN_** | we select settings |
|  | **_WHEN_** | we dont explicitly choose which key layouts each player uses |
|  | **_THEN_** | the game will use the default key layout |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to quit the game |  |
| 1 | **_GIVEN_** | we select exit |
|  | **_WHEN_** | we choose to exit the game when asked by the program |
|  | **_THEN_** | the game exits, and goes back to the home screen |
| 2 | **_GIVEN_** | we select exit |
|  | **_WHEN_** | we choose the option "no" to exit the game when asked by the program |
|  | **_THEN_** | the game does not exit, and goes back to the game |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to move my character |  |
| 1 | **_GIVEN_** | we choose to move the character |
|  | **_WHEN_** | we press the key controls defined in the settings previously |
|  | **_THEN_** | the character moves |
| 2 | **_GIVEN_** | we choose to move the character |
|  | **_WHEN_** | we press keys other than the ones we chose in the settings |
|  | **_THEN_** | the character remains in the same position |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to place a bomb |  |
| 1 | **_GIVEN_** | we place a bomb to a certain location |
|  | **_WHEN_** | we have a free bomb and we press the key to place the bomb |
|  | **_THEN_** | the bomb is placed successfully and explodes with the timer |
| 2 | **_GIVEN_** | we want to place a bomb |
|  | **_WHEN_** | we don't have any free bombs left and we press the key to place the bomb |
|  | **_THEN_** | there are no bombs placed |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to place an obstacle (from the powerups) |  |
| 1 | **_GIVEN_** | we press the key to place the obstacle |
|  | **_WHEN_** | we still have free obstacles left, and we press the key to place the obstacle |
|  | **_THEN_** | the box is placed successfully |
| 2 | **_GIVEN_** | we press the key to place the obstacle |
|  | **_WHEN_** | we have no free obstacles left, and we press the key to place the obstacle |
|  | **_THEN_** | there are no boxes placed |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to place a detonator (from the powerups) |  |
| 1 | **_GIVEN_** | we press the key to place the bomb |
|  | **_WHEN_** | we only press the key to place the bomb but not for it to explode |
|  | **_THEN_** | the bomb does not explode unless another bomb sets it off or the user detonates the bomb remotely |
| 2 | **_GIVEN_** | we place a bomb to a certain location |
|  | **_WHEN_** | we press both keys to place & detonate the bomb |
|  | **_THEN_** | the bomb explodes successfully |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I have the Roller Skate property (from the powerups) |  |
| 1 | **_GIVEN_** | I want to use the roller skate powerup |
|  | **_WHEN_** | A blasted box drops the roller skate powerup |
|  | **_THEN_** | the power up automatically starts and increases the speed of the player until the end of the game |
| 2 | **_GIVEN_** | I want to use the roller skate powerup |
|  | **_WHEN_** | the player already has the roller skate power up but another blasted box drops the roller skate powerup |
|  | **_THEN_** | the player's speed remains the same |

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to use the invincibility powerup |  |
| 1 | **_GIVEN_** | I want to use the the invincibility powerup |
|  | **_WHEN_** | A blasted box drops the invincibility powerup |
|  | **_THEN_** | the power up automatically starts with time and the player cannot die until the expiration of the powerup |

<table>
<tr>
<th>

**_AS A_**
</th>
<th>PLAYER</th>
<th>

</th>
</tr>
<tr>
<td>

**_I WANT TO_**
</td>
<td>I want to use the ghost powerup</td>
<td>

</td>
</tr>
<tr>
<td>1</td>
<td>

**_GIVEN_**
</td>
<td>I want to use the the ghost powerup</td>
</tr>
<tr>
<td>

</td>
<td>

**_WHEN_**
</td>
<td>A blasted box drops the ghost powerup</td>
</tr>
<tr>
<td>

</td>
<td>

**_THEN_**
</td>
<td>the power up automatically starts with time and the player can surpass through any boxes/obstacles/walls in the map until the expiration of the powerup</td>
</tr>
<tr>
<td>2</td>
<td>

**_GIVEN_**
</td>
<td>Im using the ghost powerup</td>
</tr>
<tr>
<td>

</td>
<td>

**_WHEN_**
</td>
<td>the player is on a box or wall tile at the end of the powerup or when it expires</td>
</tr>
<tr>
<td>

</td>
<td>

**_THEN_**
</td>
<td>the player dies</td>
</tr>
</table>

| **_AS A_** | PLAYER |  |
|------------|--------|--|
| **_I WANT TO_** | I want to use the blast range powerup |  |
| 1 | **_GIVEN_** | I want to use the blast range powerup |
|  | **_WHEN_** | A blasted box drops the blast range powerup |
|  | **_THEN_** | wherever the player places the bomb, the blast range will expand & increase by 1 tile in all 4 directions for the rest of the game |