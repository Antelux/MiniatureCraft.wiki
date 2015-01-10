# Level API Documentation

### Level.getTexture( Dimension, X, Y )
_**Return Value:**_ BackgroundColor, ForegroundColor, TextCharacter
Returns the top-most * (currently visible) texture there is based on the given points.

### Level.setWorld( World )
Sets the world for other API's to refer to when functioning.

### Level.getWorld()
_**Return Value:**_ currentWorld
Returns the current world being used by other APIs.

### Level.updateArea( Dimension, StartX, StartY, EndX, EndY )
Updates the specified area of the world by making liquids flow, grass grow, scripts run, etc.

### Level.convertID( ID )
_**Return Value:**_ _Number or String_
Takes an ID and converts it into it's string equivalent.

Level.convertID(1) Returns "Stone"
Level.convertID("Stone") Returns 1

### Level.checkForCollision( Dimension, X, Y )
_**Return Value:**_ _Boolean_
Checks if there is a block obstructing a player or entity from going over given coordinates.

### Level.setData( Dimension, X, Y, newData )
Sets the world data for the given point. 
newData is a table structured like this: 
local exampleData = {
	Block = {ID = _Number_ or _False_}, 
	Tile = {ID = _Number_ or _False_}
}

You can give both a Tile and Block to reassign, or just one.
Level.setData(0, 10, 10, {Block = {ID = 1}})
This sets the block at 10, 10 in dimension 0 to 1, or stone.


### Level.getData( Dimension, X, Y )
_**Return Value:**_ {
				Block = {ID = _Number_ or _False_}, 
				Tile = {ID = _Number_ or _False_}
			    }

Returns the data of the world from the specified coordinates and dimension.

### Level.setOffset( X, Y )
Sets the camera offset, affecting what part of the world the player will be seeing.

### Level.getOffset()
_**Return Value:**_ _Number_, _Number_

Returns the current offset of the camera.

### Level.generateWorld( _Table_ )
_**Return Value:**_ _World_
Generates a new world, just like the ones used in the game. It uses a premade world created by the function Level.newWorld()

### Level.newWorld( Length, Width )
_**Return Value:** _Table_
Using this function will create a table for the function level.generateWorld() to use later.



## Undocumented Functions ( + Reasons )
### Level.chance(blockTable, totalPercent)
This function is widely used in my world generation algorithum. However, it doesn't work at ALL how it should, and isn't recommended to be used. It's rather complicated how it determines an ID to use, and even I don't fully understand why it produces such results.

### Level.checkForIDs(findID, topLayer, startX, startY, endX, endY)
This function hasn't been completed yet.

### Level.replaceIDs(originalID, newID, topLayer, startX, startY, endX, endY)
This function hasn't been completed yet.
***
