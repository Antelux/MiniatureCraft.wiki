# MiniatureCraft API Documentation

Here, you can find the full documentation for the game's multiple APIs.
Don't be afraid to poke around!

### API Documentation 
* [Level API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/Level-API-Documentation)
* [Player API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/Player-API-Documentation)
* [Menu API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/Menu-API-Documentation)
* [Crafting API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/Crafting-API-Documentation)
* [File API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/File-API-Documentation)
* [Entity API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/_new)
* [Chat API](https://github.com/DetectiveSmith/MiniatureCraft/wiki/Chat-API-Documentation)

### Making Our First Mod (Incomplete Tutorial)
Assuming you've checked out the above APIs, and are familiar with their functions, you can begin to create your first mod!

## Adding in Assets.
Now, we're going to create a table. You can name it anything. I'll name mine "myAssets".

```lua
myAssets = {}
```

Simple. Now, we want to create a new asset, so we need to give it an ID. Generally, IDs that are above 500 are free, so lets use 501.

```lua
myAssets = {
  [501] = {}
}
```

The index of the table is the ID. The ID should **always** be a number. Now, lets put in some basic info.
The table should have a string called "name", which is the name of our asset. 

```lua
myAssets = {
  [501] = {name = "MyBlock"}
}
```

Now, of course you'll need more data than just a name. We can define a health. If our block is unbreakable, put `unbreakable = true` instead of any health variables. Assuming our block is breakable, lets put:

```lua
myAssets = {
  [501] = {name = "MyBlock", health = 10}
}
```

For reference, look at this:
Wood Tools: 1-3 Damage
Stone Tools: 2-4 Damage
Iron Tools: 3-5 Damage
Gold Tools: 4-6 Damage
Gem Tools: 5-7 Damage

Our block is as strong as wood. Lets move on.
We need our block to have a texture, so we define a texture table. Looks something like this.

```lua
texture = {backgroundColor OR none, foregroundColor, foregroundCharacter}
```

Lets make our asset look like bricks.

```lua
myAssets = {
  [501] = {name = "MyBlock", health = 10, texture = {colors.red, colors.white, "#"}}
}
```

We also need to tell the game what kind of asset this is. This is achieved by giving it a string called type.
In our case, this is a block, so it will be `type = "block"`.

```
myAssets = {
  [501] = {name = "MyBlock", health = 10, type = "block", texture = {colors.red, colors.white, "#"}}
}
```

We also want the game to drop the block when broken. Lets give it a drop table.
The table goes in this format: `drop = {id, amount, id, amount, id, ...}`

So, we want to have the game drop 2 bricks every time one is broken. Lets add in the appropriate code.

```lua
myAssets = {
  [501] = {name = "MyBlock", health = 10, drop = {501, 2}, type = "block", texture = {colors.red, colors.white, "#"}}
}
```

Our brick is a special brick. We want it to only be broken by an axe. We give it a string called toolNeeded.
The string "toolNeeded" should correspond to the "type" of the tool. The main tool types are "sword," "pickaxe," "axe," "shovel," and "hoe." Don't worry though, we can define our own tool types as well.

```lua
myAssets = {
  [501] = {name = "MyBlock", health = 10, drop = {501, 2}, type = "block", toolNeeded = "axe", texture = {colors.red, colors.white, "#"}}
}
```

Now, all of a sudden, you want your brick to flash red and blue. Simple. The texture table accepts as many textures as you like, given there's enough to form a new animation. Your texture table should always add up to a multiple of 3 (3, 6, 9, 12, etc).

Here's how we do it for our situation:

```lua
texture = {colors.red, colors.white, "#", colors.blue, colors.white, "#"}
```

Simple right? We just add in the extra animation part to the end of the table like shown before.
Lets put it all together.

```lua
myAssets = {
  [501] = {name = "MyBlock", health = 10, drop = {501, 2}, type = "block", toolNeeded = "axe", texture = {colors.red, colors.white, "#", colors.blue, colors.white, "#"}}
}
```

Awesome! You finished making your first asset. Now we need the game to load it. We do this by using the function `File.addMod()`. This function takes a table. Lets see what it accepts. 

`File.addMod({Name, Author, Info, Assets})`
"Name" should be a string, and is the name of our mod. This is optional.
"Author" should be a string, and it's your name! This is optional.
"Info" should be a string, and it's a description of your mod. This is optional.
"Assets" is the table of our assets. This is required.

Lets fill in the function to suit our needs.

```lua
File.addMod({"My Mod", "Tutorial", "This is an example mod.", myAssets})
```

Great! Now lets put it all together. Our file should look like:

```lua
myAssets = {
  [501] = {name = "MyBlock", health = 10, drop = {501, 2}, type = "block", toolNeeded = "axe", texture = {colors.red, colors.white, "#", colors.blue, colors.white, "#"}}
}

File.addMod({"My Mod", "Tutorial", "This is an example mod.", myAssets})
```

After you've done this, drop the file into your Mods folder, and run the game. You've just created your first mod!

Now, you didn't set the recipe for it. The only way to see it is by going into creative mode, or by spawning one in (Do /help in game to see a list of commands, they're similar to the minecraft ones).

This tutorial will cover adding recipes, world generation code, and more. For now, refer to [here](https://github.com/DetectiveSmith/MiniatureCraft/blob/master/Assets) for the different types of assets and what they do. I look forward to your future mod!