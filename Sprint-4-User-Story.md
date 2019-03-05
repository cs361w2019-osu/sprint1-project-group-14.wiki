**Story:** Space Laser

As a player who appreciates a variety in weapons, I want there to be an alternative weapon, a "space laser", so that I can sink enemy submarines.

**Conversation:** 

After the a player sinks their first ship, the player should receive a new weapon called the space laser. The space laser allows the player to hit submarines that are in a submerged state.

**Confirmation:**

If an opponent's ship has no yet been sunk, the player can only use the default weapon.
If a player sinks an opponent's ship, the player's weapon is upgraded to a space laser.
If an opponent's submarine is hit by a regular weapon, it is does not take a hit.
If an opponent's submarine is hit by a space laser, it does take a single hit of damage.

**Estimated:** 1 hour

***

**Story:** Submarine

As a player who appreciates a variety in ships, I want there to be a larger ship called the submarine.

**Conversation:** 
A new ship is to be added of length 4 and width 2. Starting from the top-left (0,0), the ship's shape will be (1,0), (1,1), (1,2), (1,3), (0,2).

The captain's quarters will be in the rightmost square (1,3).

**Confirmation:**
The ship is place-able in-game.
There is highlighting for the ship placement.
The UI reflects the new ship available.

**Estimated:** 1 hour

***

**Story:** Submerging

As a player who enjoys strategic depth, I want the submarine to be able to be placed at a lower depth so I can have more variety in ship placement.

**Conversation:** 
The submarine can be placed at 0-depth (default being 1-depth). 0-depth ships cannot be sunk by the default weapons. The submarine can also be placed at 1-depth if the user so wishes.

**Confirmation:**
The submarine can be placed submerged (0-depth).
The submarine can be placed unsubmerged (1-depth).
There is a button that controls the depth placement.
The default weapon cannot sink 0-depth ships.
Submerged ships can be on the same square as unsubmerged ships.

**Estimated:** 2 hour
