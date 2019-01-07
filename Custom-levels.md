**Note: Custom levels are still WIP in MarvInc and the API may change in a non-retrocompatible way until we release it as stable**

Custom levels are puzzles made by the community. Marvellous Inc allows for easy
level creation through the [Lua language](http://lua.org/). This guide
aims to cover two main topics: how to install a user-made level from the
end user's perspective, and how to create your own level as a community
contributor.

# Table of Contents

- [Downloading a Steam Workshop level](#downloading-a-steam-workshop-level)
- [Manually installing a custom level](#manually-installing-a-custom-level)
- [Creating your own level](#creating-your-own-level)
   * [Email script](#email-script)
   * [Level script](#level-script)
      + [Meta and Objective](#meta-and-objective)
      + [Importing assets](#importing-assets)
      + [The Floor Layer](#the-floor-layer)
      + [Invisible walls](#invisible-walls)
      + [The Objects Layer](#the-objects-layer)
      + [Objects](#objects)
         - [Bucket](#bucket)
         - [Obstacle](#obstacle)
         - [Dead](#dead)
         - [DeadSwitch](#deadswitch)
         - [Lava](#lava)
         - [Container](#container)
         - [Console](#console)
         - [Emitter](#emitter)
      + [Game](#game)
      + [Bot](#bot)
- [Uploading a level to Steam Workshop](#uploading-a-level-to-steam-workshop)

# Downloading a Steam Workshop level

To download a Steam workshop level, simply subscribe to it in our Workshop page. Then, once the download is complete, the level should show up in the Puzzle List tab under "Steam Workshop" in the [custom] section.

# Manually installing a custom level

Custom levels should be installed in MarvInc's local user directory
under the `custom` subdirectory.

Binary distribution|Local user directory
-------------------|--------------------
LÖVE2D (Linux)|`/home/user/.local/share/love/marvellous`
AppImage (Linux)|`/home/user/.local/share/marvellous`
Windows XP|`C:\Documents and Settings\user\Application Data\marvellous`
Windows Vista, 7, 8, 10|`C:\Users\user\AppData\Roaming\marvellous`
Mac|`/Users/user/Library/Application Support/marvellous/`

From now on we assume the alias `/` as the local user directory. So
`/saves` is the same as `~/.local/share/marvellous/saves` on the
AppImage distribution.

Custom levels are directories inside `/custom`. Every custom level
contains an `email.lua` script for email triggers, and a `level.lua`
script for the puzzle itself. It may also contain assets used in the
level. The name of the custom level directory is a unique ID used by the
level parser, and should only contain ASCII characters and no
whitespaces.

To install a custom level to your copy of MarvInc, simply copy the
level directory into `/custom`.

Whenever the game starts, it scans for custom levels and triggers any
unsent emails.

# Creating your own level

As mentioned in the previous section, a custom level is a directory
inside `/custom` containing the following files:

1. `email.lua` - a script for triggering emails
2. `level.lua` - the level script
3. Any assets used in the level or email script

We now separately describe each script at a time.

## Email script

The email script is in charge of handling the email side of the custom
level. The attentive reader may have noticed that MarvInc relies heavily
on emails. And this shouldn't be any different for custom levels. Custom
puzzles in MarvInc may be played either by replying the level's main
email, or through the Puzzle List tab.

Mailing in the `email.lua` script is done through the `Email` class.

```lua
Email
  -- Fields
    Email.Title   -- The email title (string)
    Email.Text    -- The email body (string)
    Email.Authors -- The email author (string)
  -- Methods
    Email:new()              -- Creates a new Email object
    Email:Attach(key)        -- Attaches an image to the email
    Email:Portrait(key)      -- The email author's portrait
    Email:SetMain(bool)      -- Whether this email should contain a reply button to start the puzzle
    Email:SetDeletable(bool) -- Whether this email should be deletable
```

To attach an image to the email body, or to add a portrait, you must
first import the image into the game's database.

```lua
Import:Image(key, path) -- Imports an image in path and attributes to key
```

All paths should be relative to the custom level directory. So we'd have
something like this:

```lua
mail = Email:new()
Import:Image("portrait", "assets/portrait.png")
mail:Portrait("portrait")
```

With our custom level directory tree:

```
level_name
├── email.lua
├── level.lua
└── assets
    └── portrait.png
```

A sample email script can be found in our [repo](https://github.com/MarvellousSoft/MarvInc/tree/dev/marv/lparser/sample_level).

## Level script

The level script handles the puzzle's logic. It is a bit more complex
than the email script, but follows the same structure as `email.lua`.

We describe each namespace and class available in the `level.lua`
script. For more details and information, see the sample level script in
our [repo](https://github.com/MarvellousSoft/MarvInc/tree/dev/marv/lparser/sample_level).

### Meta and Objective

To set the puzzle's meta information, such as puzzle name, ID, number of
available lines of code, memory or objective, we have to modify the
values in the `Meta` namespace.

```lua
Meta
  -- Fields
    Meta.Name   -- puzzle name (string)
    Meta.ID     -- puzzle ID (string)
    Meta.Lines  -- number of lines code available to player (int)
    Meta.Memory -- number of registers available to player (int)
    Meta.Info   -- extra puzzle information, such as tips or additional objectives (string)
```

The `Objective` namespace is in charge of displaying and keeping track
of the puzzle's goals.

```lua
Objective
  -- Fields
    Objective.Text  -- objective text displayed in the Info tab (string)
    Objective.Check -- function keeping track of objectives, returns true if all goals are met (function() bool)
```

### Importing assets

Just like in `email.lua`, we may want to import images to be used in our
levels. We do this by using the `Import` class. It is a bit different
than its `email.lua` counterpart, as it contains two additional methods.

```lua
Import
  -- Methods
    Import:Image(key, path)     -- imports image path as key
    Import:Sprite(key, n, path) -- imports a spritesheet with n frames from path as key
    Import:Tile(key, path)      -- imports a tile image path as key
```

### The Floor Layer

The map is drawn from a block of text. The `Floor` class takes care of
generating the floor tiles.

```lua
Floor
  -- Fields
    Floor.L -- the floor layer as a string representation (string)
  -- Methods
    Floor:Register(key, char) -- registers a character as a tile
    Floor:PlaceAt(key, x, y)  -- places a tile at position (x, y)
```

The floor layer `Floor.L` is represented as a single string of
characters, where each character position `i` is the position `(i %
ROWS, i / COLS)` in the actual map. As an example:

```lua
Floor.L = "....................."..
          "....................."..
          "......*.......*......"..
          "......***...***......"..
          "......*..*.*.**......"..
          "......*...*...*......"..
          "......*.......*......"..
          "....................."..
          ".......@..@..@......."..
          "........@.@.@........"..
          "......@@@@@@@@@......"..
          "........@.@.@........"..
          ".......@..@..@......."..
          "....................."..
          "......=========......"..
          "..........=.........."..
          "..........=.........."..
          "..........=.........."..
          "..........=.........."..
          "......=========......"..
          "....................."
```

The above floor layer is a valid map. It must always contain 441
characters. Each character in the floor layer may represent a different
floor tile through `Floor:Register`.

```lua
Floor:Register("white_floor", '.')
Floor:Register("red_tile", '*')
Floor:Register("green_tile", '@')
Floor:Register("blue_tile", '=')
```

Alternatively, one may place specific tiles by giving their position
through the `Floor:PlaceAt` method.

```lua
Floor:PlaceAt("blood_splat_1", 0, 0)
Floor:PlaceAt("blood_splat_2", ROWS-1, COLS-1)
```

The constants `ROWS` and `COLS` are available in the level script and
returns the number of ROWS and COLS in the map.

Any unregistered characters are assumed to be empty and will not be
drawn.

### Invisible walls

Invisible walls are created through the `InvWall` class.

```lua
InvWall
  -- Fields
    InvWall.L -- a representation of the invisible walls (string)
  -- Methods
    InvWall:Wall(x, y)   -- create an invisible wall at (x, y)
    InvWall:NoWall(x, y) -- clear (x, y) of any invisible wall
```

Just like the floor layer, we represent invisible walls through a
string.

```lua
InvWall.L = "000000000000000000000"..
            "000111111111111111000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000100000000000001000"..
            "000111111111111111000"..
            "000000000000000000000"
```

Positions marked with a 0 indicate no invisible wall. A 1 creates an
invisible wall at the indicated position.

### The Objects Layer

The objects layer `Objects.L` works in a similar fashion to the floor
layer.

```lua
Objects
  -- Fields
    Objects.L -- the objects layer as a string representation (string)
  -- Methods
    Objects:Register(obj, char) -- registers a character as an object
    Objects:PlaceAt(obj, x, y)  -- places an object at position (x, y)
```

The objects layer:

```lua
Objects.L = "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "--------------b------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"..
            "---------------------"
```

### Objects

An object is a representation of an in-game object. It is a copy and a
template of the real thing. We create objects by calling their
constructors.

Some objects may accept a colorifying argument. This will draw the
object under a certain color scale. If you don't want to color over, use
'white' instead. This will retain the object's original colorscale.

#### Bucket

```
// A Bucket. Stores liquid dropable content.
Bucket(content, cnt_color)
    content   - initial content of this bucket ['paint', 'water', 'empty']
    cnt_color - color of contents [see /classes/color for a list of colors]
```

#### Obstacle

```
// An Obstacle. Doesn't allow player to move to this object's tile position.
Obstacle(bg, key, d, c)
    bg  - whether to draw the background (floor) image behind this object [boolean]
    key - this object's reference key [string]
    d   - delay if it's a sprite [float]
    c   - color [string]
```

#### Dead

```
// A Dead. Terrible naming, I know. This is an object that kills the bot on touch (when bot reaches
// this object's tile position.
Dead(bg, key, bg, c, d)
    bg  - whether to draw the background (floor) image behind this object [boolean]
    key - a reference key either to a sprite or image [string]
    c   - color to be used to color over this object [string]
    d   - if key is a reference to a sprite, d is how fast the sprite should cycle (higher is faster) [float]
```

#### DeadSwitch

```
// A DeadSwitch. A Dead object that can be "switched" on (kill mode) or off (harmless mode).
// Examples of DeadSwitches are Lava and Lasers.
DeadSwitch(bg, key_on, d, c, img_off, bckt)
    bg      - whether to draw the background (floor) image behind this object [boolean]
    key_on  - reference key to either a sprite or image for when the DeadSwitch is "on" [string]
    d       - if key is a reference to a sprite, d is how fast the sprite should cycle (higher is faster) [float]
    c       - color to be used to color over this object [string]
    key_off - reference key to an image for when the DeadSwitch is "off" (if nil or omitted, it just disappears) [string]
    bckt    - whether this DeadSwitch can be turned off with a bucket's content (if omitted, false) [boolean]
```

#### Lava

```
// Lava. It behaves just like real-world lava, in that if you throw water in it, it
// instantly becomes a solid piece of rock. Lava is a DeadSwitch triggered by water.
Lava()
```

#### Container

```
// A Container is an infinite source of water or paint.
Container(bg, key, d, c, cnt, cnt_c)
    bg    - whether to draw the background (floor) image behind this object [boolean]
    key   - a reference key either to a sprite or image [string]
    d     - if key is a reference to a sprite, d is how fast the sprite should cycle (higher is faster) [float]
    c     - color to be used to color over this object [string]
    cnt   - initial content of this bucket ['paint', 'water', 'empty']
    cnt_c - color of contents [see /classes/color for a list of colors]
```

#### Console

```
// A Console object is a computer that allows either input or output (but not both).
Console(img, c, bg, data, n)
    img  - key reference to an image [string]
    c    - console color [string]
    bg   - whether to draw the background (floor) image behind this object [boolean]
    data - if data is nil, then this console accepts data and is classified as 'output'. Else, the
           console is of type 'input', and the bot may take data from it. In this case, if data is
           a function with return type array, then its internal data shall be the function's return
           value. If data is an array, then this console's internal data shall be the array. [nil, func, table]
    n    - how many entries should the console show above it [int]
```

#### Emitter

```
// An emitter emits a constant stream of deadly laser to a certain direction until obstructed by something.
// An emitter can be turned on or off by a console of the same color as its laser's color.
Emitter(img, bg, c, r_key, r_bg, r_d, r_c)
    img   - key reference to an image [string]
    bg    - whether to draw the background (floor) image behind this object [boolean]
    c     - this emitter's color [string]
    r_key - laser ray's sprite reference key [string]
    r_bg  - whether to draw the background (floor) image behind this ray [boolean]
    r_d   - this laser ray's sprite delay [float]
    r_c   - this laser ray's color [string]
```

### Game

The `Game` namespace contains functions for handling game events, such
as starting and ending a puzzle, a bot's death or an end of a tick.

```
Game
  # Functions
    Game.OnStart() - callback when puzzle starts
    Game.OnEnd() - callback when player wins puzzle
    Game.OnTurn() - callback when a tick ends
    Game.OnDeath() - callback when a bot dies
```

### Bot

The bot's starting position and orientation can be set through the `Bot`
namespace.

```
Bot
  # Fields
    Bot.Position - a table containing the initial position of the bot {x, y} (table)
    Bot.Orientation - one of the following: "WEST", "NORTH", "EAST", "SOUTH" (string)
```

# Uploading a level to Steam Workshop

This only works in the Steam version of the game. To upload a level to Steam Workshop, it must be a level you created inside the `/custom` directory.
You **must** create a `workshop.ini` file, this information will be used to upload your level to Steam.

```ini
[info]
; Workshop item title
title=Test Workshop Item
; strings must be single lines, so simple "\n" are replaced with new lines.
description=Pretty nice level.\nSecond line.
; This is optional. It will be the preview image for you level.
preview=j42.png
; If you provide an id, it will replace the workshop item. If you do not, a new item will be created and this file will be updated with the correct id, so subsequent uploads will be to the same workshop item.
; If id is set, then title and description are optional, and will replace the current title and description if they're different.
;id=4815162342
```

`workshop.ini` will look like this. You need to provide a title and a description, also an optional preview image. **Don't forget** `[info]` at the top.

If this is the first time you're uploading this level, do not provide an `id`. This will be created for you and written in your `workshop.ini` file, and subsequent uploads will use that ID.

A sample `workshop.ini` can be found in our [repo](https://github.com/MarvellousSoft/MarvInc/tree/dev/marv/lparser/sample_level).