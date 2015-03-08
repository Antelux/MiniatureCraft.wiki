### Entity.updateEntities()
Updates all entities, checking if they should still exist or not.

### Entity.getEntities()
_**Return Value:**_ _table_ playerData

Gets the data for all entities, indexed by their ID (IDs in this case would be similar in the way a name is for the player).

### Entity.spawnEntity(_number_ entityID, _number_ dimension, _number_ x, _number_ y, _table_ overrideTable)
Spawns in an entity using the given arguments. _entityID_ is the asset ID of the entity. All other functions refer to _entityID_ as the entity's ID in the world. To get an entity's ID, use the function 'Entity.getEntities()'. _overrideTable_ is used to override the default values that the entity would spawn with in it's data (such as health, or direction).

### Entity.removeEntity(_number_ entityID)
Removes an entity from the world. 

### Entity.setDirection(_number_ entityID, _number_ newDirection)
Sets the direction of an entity. _newDirection_ can be a number from one to four.

### Entity.getDirection(_number_ entityID)
_**Return Value:**_ _number_ Direction

Gets the ID for an entity. 

### Entity.setHealth(_number_ entityID, _number_ healthAmount)
Sets the health for an entity. 

### Entity.getHealth(_number_ entityID)
_**Return Value:**_ _number_ healthAmount

Returns the amount of health a given entity has currently. 

### Entity.setCoordinates(_number_ entityID, _number_ x, _number_ y)
Sets the coordinates for an entity. 

### Entity.getCoordinates(_number_ entityID)
_**Return Value:**_ _number_ X, _number_ Y

Returns the current position for an entity. 

### Entity.setDimension(_number_ entityID, _number_ dimension)
Sets the dimension of an entity. _dimension_ can always be a value from -3 to 1, but some mods may add extra dimensions.

### Entity.getDimension(_number_ entityID)
_**Return Value:**_ _number_ Dimension

Returns the current dimension of an entity.

### Entity.equipItem(_number_ entityID, _number_ assetID)
Equips the entity with whatever asset _assetID_ refers to. _assetID_ can be any asset.

### Entity.getHeldItem(_number_ entityID)
_**Return Value:**_ _number_ assetID

Returns the asset ID of what they are currently using.

### Entity.move(_number_ entityID, _number_ moveAmount, _boolean_ checkForCollision)
Moves an entity _moveAmount_ times in the direction they're currently facing in. Set _checkForCollision_ as true if you want the entity to be able to move through blocks.

### (To do) Entity.attack(_number_ entityID, _string_ playerName) 
This function needs to be completed.