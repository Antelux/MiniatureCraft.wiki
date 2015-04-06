### Level.getTexture( _number_ Dimension, _number_ X, _number_ Y )
_**Return Value:**_ _number_ BackgroundColor, _number_ ForegroundColor, _number_ TextCharacter

Returns the top-most (currently visible) texture there is based on the given coordinates.

### Level.setInGame( _boolean_ )
Sets whether or not the user is in game.

### Level.isInGame()
_**Return Value:**_ _boolean_

Returns _true_ if the user is currently in game. _false_ otherwise.

### Level.setSingleplayer( _boolean_ )
Sets whether or not the game is in single player mode.

### Level.isSingleplayer()
_**Return Value:**_ _boolean_

Returns _true_ if the user is playing in singleplayer. _false_ otherwise.

### Level.getLightingMap()
_**Return Value:**_ _table_ lightingMap

Returns the lighting map, used to tell the game where there is and isn't light.

### Level.setTime( _number_ Time )
Takes a number to set as the time in game. Can be any number between 0 and 24.

### Level.getTime()
_**Return Value:**_ _number_ Time

### Level.setWorld( _table_ World )
Sets the world for other API's to refer to when functioning.

### Level.getWorld()
_**Return Value:**_ _table_ currentWorld

Returns the current world being used by other APIs.

### Level.getSize()
_**Return Value:**_ _number_ worldWidth, _number_ worldHeight

Returns the width and height of the world.

### Level.setSpawnPoint( _table_ newSpawn )
Sets the spawn point of the world where players will respawn at. _newSpawn _ should be in the format '{x, y}'.

### Level.getSpawnPoint()
_**Return Value:**_ _table_ spawnPoint

Returns a table value of the current spawnPoint in the format '{x, y}'.

### Level.updateArea( _number_ Dimension, _number_ StartX, _number_ StartY, _number_ EndX, _number_ EndY )
Updates the specified area of the world by making liquids flow, grass grow, scripts run, etc.

### Level.convertID( _number or string_ ID )
_**Return Value:**_ _number or string_ ID

Takes an ID and converts it into it's string equivalent.

'Level.convertID(1)' Returns "Stone"

'Level.convertID("Stone")' Returns 1

### Level.checkForCollision( _number_ Dimension, _number_ X, _number_ Y )
_**Return Value:**_ _Boolean_

Checks if there is a block obstructing a player or entity from going over given coordinates.

### Level.setData( _number_ Dimension, _number_ X, _number_ Y, _table_ newData )
Sets the world data for the given point. 
newData is a table structured like this: 
local exampleData = {
	Block = {ID = _Number_ or _False_}, 
	Tile = {ID = _Number_ or _False_}
}

You can give both a Tile and Block to reassign, or just one.
Level.setData(0, 10, 10, {Block = {ID = 1}})
This sets the block at 10, 10 in dimension 0 to 1, or stone.

### Level.getData( _number_ Dimension, _number_ X, _number_ Y )
_**Return Value:**_ _table_ {
				Block = {ID = _Number_ or _False_}, 
				Tile = {ID = _Number_ or _False_}
			    }

Returns the data of the world from the specified coordinates and dimension.

### Level.setOffset( _number_ X, _number_ Y )
Sets the camera offset, affecting what part of the world the player will be seeing.

### Level.getOffset()
_**Return Value:**_ _number_ OffsetX, _number_ OffsetY

Returns the current offset of the camera.

### Level.generateWorld( _table_ WorldBase )
_**Return Value:**_ _table_ World

Generates a new world, just like the ones used in the game. It uses a premade world created by the function Level.newWorld()

### Level.newWorld( _number_ Length, _number_ Width )
_**Return Value:**_ _table_ WorldBase

Using this function will create a table for the function level.generateWorld() to use later.


Returns the current in game time.



## Undocumented Functions ( + Reasons )
### Level.chance(blockTable, totalPercent)
This function is widely used in my world generation algorithum. However, it doesn't work at ALL how it should, and isn't recommended to be used. 

### Level.checkForIDs(_number_ findID, _boolean_ topLayer, _number_ startX, _number_ startY, _number_ endX, _number_ endY)
This function hasn't been completed yet.

### Level.replaceIDs(_number_ originalID, _number_ newID, _boolean_ topLayer, _number_ startX, _number_ startY, _number_ endX, _number_ endY)
This function hasn't been completed yet.

### Level.worldBase( _number_ Length, _number_ Width )
This needs a reason.
***