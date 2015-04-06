### Menu.drawMenuBox()

### Menu.Write()

### Menu.newInterface( _string_ interfaceName, _function_ newInterface)
Creates a new interface for blocks and other stuff to have.
The arguments passed to the function will be a table of events. ( i.e. {os.pullEvent()} )

### Menu.getInterface( _string_ interfaceName )
_**Return Value:**_ _function_ interface

Returns an interface, which is ran by passing a table of events to it.
Crafting = Menu.getInterface("Crafting")
Crafting({os.pullEvent})
Used mainly by the game loop.