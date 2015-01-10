### Player.newPlayer( playerName )
Creates new player data for the specified name.
Player.newPlayer("Player") Creates a new player named "Player" to use with the Player API.

### Player.setDirection( playerName, newDirection )
Sets the direction of a player.
Note: _newDirection_ MUST BE a number between 1 and 4.
1 = North, 2 = East, 3 = South, 4 = West.

### Player.getDirection( playerName )
_**Return Value:**_ _Number_
Returns the numerical value of the player's direction.

### Player.lockDirection( playerName, _Boolean_)
Sets whether or not the player can change their direction or not.
This function is used when pressing Shift in game.

### Player.lockedDirection( playerName)
_**Return Value:**_ _Boolean_
Returns true or false if the player has their direction locked or not.

### Player.setHealth( playerName, _Number_ )
Sets the players health to the give value. 20 is the highest, being 20 half hearts, or 10 full hearts.

### Player.getHealth( playerName, _Number_ )
_**Return Value:**_ _Number_
Gets the current player's health, a number between 0 and 20.
