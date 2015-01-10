# Level API Documentation

### Level.getTexture( Dimension, X, Y )
_**Return Value:**_ BackgroundColor, ForegroundColor, TextCharacter

Returns the top-most (currently visible) texture there is based on the given points.

### Level.setWorld( World )

Sets the world for other API's to refer to when functioning.

### Level.getWorld()
_**Return Value:**_ currentWorld

Returns the current world being used by other APIs.

### Level.updateArea( Dimension, StartX, StartY, EndX, EndY )

Updates the specified area of the world by making liquids flow, grass grow, scripts run, etc.

### Level.convertID( ID )

Takes a asset number ID

