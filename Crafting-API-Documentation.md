### Crafting.setCraftingTable( _number_ ID, _string_ Title, _number_ X, _number_ Y, _number_ Width, _number_ Height)
Creates a new crafting table. The ID given is the ID of the block, and the title is the title of the GUI. The X, Y, Width, and Height are also used when drawing the GUI. 

### Crafting.getCraftingTables() 
_**Return Value:**_ _table_ craftingTables

Returns a table of all the blocks which are crafting tables and their data.

### Crafting.isCraftingTable(_number_ ID)
_**Return Value:**_ _number_ craftingTable

Returns a number if the ID is one of a crafting table. The number is the index number for the ID in Crafting.getCraftingTables()

### Crafting.setRecipe(_number_ ID, _number_ Output, _number_ outputAmount, _table_ Input)
Sets a new recipe for a crafting table. The ID specified is which crafting table. The Output is the ID of the asset to give. The outputAmount is how many to give. Input is table, structured where you give the ID, then the amount required. {2, 2, 226, 1} -> Requires 2 wood, and 1 stick, whereas the first 2 is the ID for the wood, and the 226 is the ID for the stick. You can have as many requirements as you want. {ID, amountNeeded, ID, amountNeeded, ID...}

Examples:

Crafting.setCraftingTable(13, "CRAFTING", 2, 4, 18, 14)

Crafting.setRecipe(13, 100, 1, {2, 2, 226, 1}) -- Wooden Sword

Crafting.setRecipe(13, 105, 1, {1, 2, 226, 1}) -- Stone Sword