Position is not correct: When trying to place a ship on the game board, position is not defined properly. Eg: choosing to place ship at 3,3 but appears at 1,1.
The game does not identify the correct places of other ships as well, because of the above issue. [FIXED].

Play button: Sometimes the play button does not work.

Randomise sometimes generates errors: Randomise does not always generate a valid ship arrangement causing the play button to disappear
Sometimes errors will display when randomising, but the arrangement appears valid and the player is able to continue

AddExplosion uses animation for splash, not explosion. [FIXED]

Difficulty: Easy difficulty behaves as if on hard due to bug with case statement in GameController.vb

Shot count: Game counts your shot even if you click on a tile that generates "already shot" error [FIXED]

The vertical ship direction button becomes unclickable once the other direction button has been clicked. The click area appears to instead affect the ship placement despite being off the deployment board.

A file named siren.wav is loaded by GameResources, but is missing from the data. [FIXED]

# Fixes for converted code
* Needs namespace declaration in files.
* Needs links to libraries in files.
* Foreach loops lack variable type.
* SwinGame keycodes are incorrect for C# library