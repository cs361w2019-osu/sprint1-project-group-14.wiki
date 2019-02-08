The top 3 design ideas from the original [[designs prototypes|UI-Design-Prototypes]] were merged together to create a final design consisting of three versions: **Blank**, **Middle**, and **Error**. These designs are used for the UI of the Battleships game. 


### Top three original designs:
- Andrew Quach: Design 1

We chose this design because the status bar allows for flexibility in conveying information to the user, improving learnability. The status bar can be used to convey what the player should do (placing/attacking), what actions are invalid (error reporting), and who won. This design also provided a good separation between the player and the opponent, providing good memorability.

- Yuchen Wen: Design 1

This design was chosen for its attack status reporting at the bottom. Showing the user what their attack did or did not do allows us to up the impact of each turn. The satisfaction of knowing your attack sunk an opponent ship can be pronounced with strong colors in the attack status box.

- Stan Lyakhov: Design 2

The layout was the strong point of this design. Having the ships next to the gameboard provides a more unified feel. The ships can clearly be tied to a player, meaning it can serve as a visual cue to what ships the player has left (e.g. make the sunk ships red).

## Blank
- **Learnability:** The status page gives directions, telling the player to place the ships on the board.
- **Efficiency:** Placing ships is simple: just click on the ship icon and the location on the board. An alignment changing button is also conveniently placed.
- **Memorability:** Since the battleships game is very simple and well known, it does not require much to gain proficiency in. The status bar makes sure that the used gains the information regardless, and can quickly relearn the information if forgotten.
- **Errors:** The designs will disallow and alert the user if they perform and illegal actions that can break the game (e.g. placing ships out of bounds of the board).
- **Satisfaction:** The design relies on a simple interface to deliver satisfaction. In the implementation, changing colors upon user action will be used to reinforce that feeling.

[[images/DesignFinalStart.png]]

## Middle

- **Learnability:** The status page tells the user whose turn it is, and which action is expected (e.g. attack). 
- **Efficiency:** The action of attacking an opponents ship requires the user to click on the cell of the opponent's grid: a very efficient action.
- **Memorability:** The user may forget which board belongs to which player. To combat that, the boards will be labeled. Furthermore, the board on which action is not expected will be left grayed out, to indicate that no action is required.
- **Errors:** If the user attempts to attack an already attacked square, they will be alerted, as the action is inefficient, and wastes a turn. 
- **Satisfaction:** Whenever a ship is hit or sunk, it will be given a different color. This should make the player feel like they are coming closer to accomplishing their goal and winning the game. Additionally, the player will be rewarded with a winner status upon victory.

[[images/DesignFinalMiddle.png]]

## Error

- **Learnability:** Not applicable. The error page informs the user of the error in plain English.
- **Efficiency:** The design uses well visible labels to efficiently convey the warnings.
- **Memorability:** Not applicable. There isn't anything that needs to be remembered. The design simply displays the error that the user committed.
- **Errors:**  The user will not be allowed to make an invalid action. The flashing error signals will be displayed whenever errors are made.
- **Satisfaction:** The errors are not made to provide satisfaction per se, but they make sure the user isn't aimlessly clicking, and gets appropriate feedback from the program even when an invalid action is made.

[[images/DesignFinalError.png]]