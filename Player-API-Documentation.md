### Player.newPlayer( _string_ playerName )
Creates new player data for the specified name.

Player.newPlayer("Player") Creates a new player named "Player" to use with the Player API.

### Player.updatePlayers()
Updates players, verifying if they should exist or not.

### Player.setDirection( _string_ playerName, _number_ newDirection )
Sets the direction of a player.

Note: _newDirection_ **MUST BE** a number between 1 and 4.

1 = North (Up), 2 = East (Right), 3 = South (Down), 4 = West (Left).

### Player.getDirection( _string_ playerName )
_**Return Value:**_ _number_

Returns the numerical value of the player's direction.

### Player.lockDirection( _string_ playerName, _Boolean_)
Sets whether or not the player can change their direction or not.
This function is used when pressing Shift in game.

### Player.lockedDirection( _string_ playerName )
_**Return Value:**_ _Boolean_

Returns true or false if the player has their direction locked or not.

### Player.isAlive( _string_ playerName )
_**Return Value:**_ _Boolean_

Returns true or false whether the player is alive or not.

### Player.setHealth( _string_ playerName, _number_ Health )
Sets the players health to the give value. 20 is the highest, being 20 half hearts, or 10 full hearts.

### Player.getHealth( _string_ playerName)
_**Return Value:**_ _number_ Health

Gets the current player's health, a number between 0 and 20.

### Player.hurt( _string_ playerName, _number_ damageAmount ) 
Hurts the player with _damageAmount_ of damage.

### Player.heal( _string_ playerName, _number_ healAmount ) 
Heals the player with _healAmount_ of health.

### Player.setEnergy( _string_ playerName, _number_ Energy)
Sets the players energy to the give value. 20 is the highest.

### Player.getEnergy( _string_ playerName)
_**Return Value:**_ _number_ Energy

Gets the current player's energy, a number between 0 and 20.

### Player.setCoordinates( _string_ playerName, _number or string_ X, _number or string_ Y)
Sets the current player's coordinates. Instead of using numbers, strings can also be used to set the coordinates.

Player.setCoordinates("Player", 5, 3) Sets player "Player"'s coordinates to X: 5, Y: 3.

Player.setCoordinates("Player", "add1", "sub3") Adds 1 to player "Player"'s X coordinate, and subtracts 3 from their Y coordinate.

### Player.getCoordinates( _string_ playerName)
_**Return Value:**_ _number_ X, _number_ Y

Returns the current player's coordinates.

### Player.setDimension( _string_ playerName, _number_ Dimension )
Sets the dimension of the current player.

### Player.getDimension( _string_ playerName )
_**Return Value:**_ _number_ Dimension

Gets the current dimension of a player.

### Player.setName( _string_ playerName, _string_ newPlayerName )
Renames the current player to something else.

### Player.getNames()
_**Return Value:**_ _table_ playerNames

Returns a table of player names, indexed by number and accessible via for loop.

### Player.setPlayers( _table_ newPlayerData )
Sets the current playerData, which holds all the data for every player, to a new table.

### Player.getPlayers()
_**Return Value:**_ _table_ playerData

Gets the data for all players.

### Player.setMode( _string_ playerName, _number_ Mode )
Sets the mode for the current player. Can be 0 (Survival) or 1 (Creative).

### Player.getMode( _string_ playerName )
_**Return Value:**_ _number_ Mode

Gets the current mode for a player.

### Player.setColor( _string_ playerName, _number_ Color )
Sets the color for the current player. Can be any (usable) color.

### Player.getColor( _string_ playerName )
_**Return Value:**_ _number_ Color

Gets the current color for a player.

### Player.giveItem( _string_ playerName, _number_ ID, _number_ Amount )
Gives the current player an item with the specified ID and amount.

### Player.removeItem( _string_ playerName, _number_ ID, _number_ Amount )
Removes an item from the player's inventory, specified by the ID, and the amount.

### Player.checkInventory( _string_ playerName, _number_ ID )
_**Return Value:**_ _number_ inventorySlot, _number_ Amount

Checks the player's inventory for the specified item, and returns the inventory slot it's in, as well as how many there are of it. If they're aren't any, it returns false.

### Player.setInventory( _string_ playerName, _table_ newInventory )
Sets the current player's inventory to a new one.

### Player.getInventory( _string_ playerName )
_**Return Value:**_ _table_ Inventory

Returns the current player's inventory.

### Player.setCurrentPlayer( _string_ playerName )
Sets the current player for the game and HUD to refer to. Should ONLY be used for single player.

### Player.getCurrentPlayer()
_**Return Value:**_ _string_ currentPlayer

Returns the current player.

### Player.equipItem( _string_ playerName, _number_ inventorySlot )
Equips an item, specified by where in the player's inventory it is.

### Player.getHeldItem( _string_ playerName )
_**Return Value:**_ _number_ inventorySlot

Returns the inventorySlot for an item a player is holding, if they equipped anything.

### Player.getFacingCoords( _string_ playerName )
_**Return Value:**_ _number_ X, _number_ Y

Returns the coordinates the player is directly facing at.

### Player.useItem( _string_ playerName )
Causes the player to use what ever item they're holding once on whatever is directly in front of them.

## Unused / Undocumented Functions ( + Reasons )
### Player.setDefense( _string_ playerName, _number_ Defense)
Sets the players defence to the give value. 20 is the highest. Currently, in the game, defense plays no role what so ever in taking damage. It has yet to be implemented.

### Player.getDefense( _string_ playerName)
_**Return Value:**_ _number_ Defense

Gets the current player's defense, a number between 0 and 20. Look at the reason above.
