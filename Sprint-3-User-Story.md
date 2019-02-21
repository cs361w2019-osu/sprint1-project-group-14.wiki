As a bored player, I want to see extra gameplay mechanics that add variety to the game so that the game no longer gets boring after a few matches.

***

The proposed features to make the game less boring are to add a "sonar pulse" ability that allows a player to reveal a portion of the opponents board, and an armored "captain's quarters". The captain quarters can take two hits before being destroyed, but the entire ship is sunk after its destruction.

The story will be considered complete once both the sonar pulse and captain's quarters have been implemented. This means added into the backend of the game and integrated into the UI. The user will then be able to interact with the new skill and receive appropriate feedback when the sonar pulse is activated or the captain's quarters are hit.

As a player, I want to have a button that we can use the sonar, and then I can get if the ship within the sonar area.

***

The feature can give the game more way to player, the "sonar pluse" button cloud be actived after the player hit a ship, it can let the player more likely to continue the games. Much more, it can let the game more easily and have the clearer. Not only check and check.

This story complete, we will test it with the sonar and check if the sonar is working and return the right data to the user, and if the user can according the result of the sonar hit the ships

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