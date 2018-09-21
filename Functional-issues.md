Position is not correct: When trying to place a ship on the game board, position is not defined properly. Eg: choosing to place ship at 3,3 but appears at 1,1.
The game does not identify the correct places of other ships as well, because of the above issue. [FIXED].

Play button: Sometimes the play button does not work.

Randomise sometimes generates errors: Randomise does not always generate a valid ship arrangement causing the play button to disappear
Sometimes errors will display when randomising, but the arrangement appears valid and the player is able to continue[NEEDS TESTING]

AddExplosion uses animation for splash, not explosion. [FIXED]

Difficulty: Easy difficulty behaves as if on hard due to bug with case statement in GameController.vb [FIXED]

Shot count: Game counts your shot even if you click on a tile that generates "already shot" error

Lines to fix

Deployment controller: line 118-123 code needed or not?, line 133-139 code needed or not?, line 146-147 code needed or not?

Game controller: line 84,96 code needed or not?

Game resources:	line 185, 192 code needed or not?

Menu controller: line 117, 127, 140, 175 code needed or not?

Utility functions: line 101, 121 code needed or not?


The vertical ship direction button becomes unclickable once the other direction button has been clicked. The click area appears to instead affect the ship placement despite being off the deployment board.

A file named siren.wav is loaded by GameResources, but is missing from the data. [FIXED]

Animations play sound but no animation is displayed