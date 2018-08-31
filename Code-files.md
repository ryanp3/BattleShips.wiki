All code files appear to be in use.

Src

DeploymentController.vb
* Handles input for deployment phase
* Stores measurements for deployment interface
* Selecting ships, deploying ships, changing direction of ships being added, randomising deployment, ending deployment
* Draws deployment screen, updates it to reflect user input

DiscoveryController.vb
* Handles player input for discovery phase: opening menu, attacking
* Draws attack phase screen
	
EndingGameController.vb	
* Draw ‘ended game’ screen with win or lose
* Respond to input during end of game
* Reads high scores on any input

GameController.vb	
* Contains fields storing the game, player, AI, state, difficulty
* Sets up and ends game
* High level control of state, difficulty, player/AI actions
* Plays animations and sound effects

GameLogic.vb
* Opens window, loads resources and runs game loop
* Free resources on window close or quit

GameResources.vb	
* Loads images, audio, fonts
* Contains methods for interface changes

GameState.vb
* Contains enum for all game states: ViewingMainMenu, ViewingGameMenu, ViewingHIghScores, AlteringSettings, Deploying, Discovering, EndingGame, Quitting
* View and player actions differ based on state

HighScoreController.vb	
* Load, save, read, display high scores

MenuController.vb	
* Draws menu and respond to user input on menu

UtilityFunctions.vb	
* Methods for drawing and mouse input
* Stores constants for interface measurements and colours

***

Src/Model/

AIHardPlayer.vb	
* Knows directions of ships after discovering 2 tiles
* Shoots other end of ship if one end is empty
* Knows when it has hit multiple ships

AIMediumPlayer.vb
* Will try to destroy ship after finding it

AIOption.vb 
* Enum for AI difficulties

AIPlayer.vb
* Base AI for the game
* Methods to pick a location and shoot at it
* Without hard/medium, attacks randomly

AttackResult.vb	
* Gives result of attack: location, text, if any ships hit/destroyed

BattleShipsGame.vb
* Adds two players to game
* Makes sure all ships deployed before starting game
* Gives players each other’s grids after deployment
* Handles turns
* Checks if player has been defeated

Direction.vb	
* Enum for ship orientation, horizontal or vertical

ISeaGrid.vb
* Readonly interface for seagrid for attacking after deployment

Player.vb
* Stores player/enemy grids, ships, game object, hits/shots/misses
* Methods for enumerating ships, randomising deployment, shooting, checking if player defeated

ResultOfAttack.vb	
* Enum for hit, miss, destroyed ship, location already shot, gameover

SeaGrid.vb
* Grid for deployment
* Fields for grid measurements, tiles, ships, ships destroyed
* Methods for placing ships, moving ships, what happens when a tile is shot at

SeaGridAdapter.vb
* Hides ships by redrawing ship tiles to water

Ship.vb	
* Ship data: size, damage, location, orientation, deployment status, destroyed or not
* Methods for adding/clearing ship tiles

ShipName.vb	
* Enum for types of ships in the game

Tile.vb
* Tile data: row/col, ship/water, whether it has been shot
* Methods for checking for ships, adding/clearing ships, shooting tiles

TileView.vb	
* Enum for tile states: sea/ship/miss/hit