**Story:** Sonar Pulse

As a player who dislikes guessing, I want there to be a sonar pulse ability that lets you reveal a portion of the opponents board so that I can ignore areas which don't contain enemy ships.

**Conversation:** 

After the a player sinks their first ship, the player should gain two charges of the sonar pulse ability, which can be used on the player's turn instead of an attack. A sonar pulse can be activated on any tile on the board, and it should reveal the location of all enemy ship tiles within a small area. The revealed tiles from the pulse should persist between players' turns. All the rest of the tiles within the range of the sonar pulse that do not contain any ships will be left at their previous state (not marked in any way).

**Confirmation:**

If an opponent's ship has no yet been sunk, the use of sonar pulse should fail.
If a player sinks a opponent's ship and uses sonar pulse twice, sonar pulse should fail for the rest of the game.
If a player uses sonar pulse on an opponent's board after sinking a ship, the location of ships in an area should be revealed.

**Estimated:** 1.5 hours

***

**Story:** Captain's Quarters

As a strategist, I want there to be an armored captain's quarters that instantly sinks the ships so that there is more gameplay diversity.

**Conversation:** 

Each ship the square occupies should now have an HP component. The HP component determines how many attacks a part needs to take before it is hit. If an attack registers but does not destroy the part, it is considered a miss. In essence, the player does not know that a part is hit until the part is destroyed.

Ships can also now have a captain's quarters. If the captain's quarters is destroyed, the ship should instantly be sunk.

(Armored refers to an HP of 2).

Minesweepers should have the unarmored quarters on the first part.
Destroyers should have the armored quarters on the second part.
Battleships should have the armored quarters on the third part.

All other parts of the ships should be unarmored.

**Confirmation:**

By attacking the first part on the minesweeper, the minesweeper should be sunk.
By attacking the second part on the destroyer twice, the destroyer should be sunk.
By attacking the third part on the battleship twice, the battleship should be sunk.

Attacking an armored part should result in a miss until the part is destroyed (in which case it is a hit/surrender depending on the game state).

**Estimated:** 2 hours

***

**Story:** Sonar Pulse animation

As a skilled player, I want there to be a sonar pulse deployment animation that show the effect of diffusion sonar area range so that I can more intuitive to see the sonar pulse range.

**Conversation:**

When player deiced use sonar pulse and player's mouse move over to the opponent's grid, there should be a mask shows the sonar range. The scope of the sonar pulse should surround the cell currently placed by the user's mouse.

**Confirmation:**

If the player mouse enters the opponent's grid when the sonar is enabled, the scope of the sonar will be displayed centered on the mouse.
If the player's mouse moves out of the opponent's grid, the scope of the sonar disappears.

**Estimated:** 1.5 hours