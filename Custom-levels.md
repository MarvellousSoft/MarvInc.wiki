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

A sample level and email script can be found in our [repo](https://github.com/MarvellousSoft/MarvInc/tree/dev/marv/lparser/sample_level) with good documentation on how to start up.
Also browse [this directory](https://github.com/MarvellousSoft/MarvInc/tree/dev/marv/lparser/examples) for some more level examples, they contain copies of our own levels, but using the custom level API.

## Email script

The email script is in charge of handling the email side of the custom
level. The attentive reader may have noticed that MarvInc relies heavily
on emails. And this shouldn't be any different for custom levels. Custom
puzzles in MarvInc may be played either by replying the level's
email, or through the Puzzle List tab.

Mailing in the `email.lua` script is done through the `Email` namespace.

```lua
Email
  Email.SetTitle(str)       -- Sets the email title (string)
  Email.SetText(str)        -- Sets the email body (string)
  Email.SetAuthors(str)     -- Sets the email author (string)
  Email.SetAttachment(path) -- Sets the image attached to the email (path=string)
  Email.SetPortrait(path)   -- Sets the email author's portrait (path=string)
```

All paths should be relative to the custom level directory. So we'd have
something like this:

```lua
Email.SetPortrait("assets/portrait.png")
```

With our custom level directory tree:

```
level_name
├── email.lua
├── level.lua
└── assets
    └── portrait.png
```



## Level script

The level script handles the puzzle's logic. It is a bit more complex
than the email script, but follows the same structure as `email.lua`.

We describe each namespace and class available in the `level.lua`
script.

### Meta and Objective

To set the puzzle's meta information, such as puzzle name, ID, number of
available lines of code, memory or objective, we have to modify the
values in the `Meta` namespace.

```lua
Meta
  -- Functions
    Meta.SetName           -- puzzle name (string)
    Meta.SetRoomName       -- puzzle ID (string)
    Meta.SetLines          -- number of lines of code available to player (int)
    Meta.SetMemory         -- number of registers available to player (int)
    Meta.SetTestCount      -- number of tests to run (int)
    Meta.SetObjectiveText  -- objective puzzle information (list of strings)
    Meta.SetExtraInfo      -- extra puzzle information, such as tips or additional objectives (list of strings)
    Meta.SetOnStart        -- function to run once level has loaded (func)
    Meta.SetCompletedPopup -- popup shown on level completion (table)
    Meta.SetObjectiveCheck -- function that checks for objective completion (func)
```

### Importing assets

Just like in `email.lua`, we may want to import images to be used in our
levels. We do this by using the `Import` namespace.

```lua
Import
  -- Functions
    Import.Image(key, path)     -- imports image path as key
    Import.Tile(key, path)      -- imports a tile image path as key
```

### The Floor Layer

The map is drawn from a block of text. The `Floor` namespace takes care of
generating the floor tiles.

```lua
Floor
  -- Functions
    Floor.SetAll(str)         -- fills the floor with the given tiles
    Floor.Register(key, char) -- registers a character as a tile
    Floor.PlaceAt(char, x, y) -- places a tile of character type char at position (x, y)
```

The floor layer is represented as a single string of
characters, where each character position `i` is the position `(i %
ROWS, i / COLS)` in the actual map. As an example:

```lua
Floor.SetAll("....................."..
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
             ".....................")
```

The above floor layer is a valid map. It must always contain 441
characters. Each character in the floor layer may represent a different
floor tile through `Floor.Register`.

```lua
Floor.Register("white_floor", '.')
Floor.Register("red_tile", '*')
Floor.Register("green_tile", '@')
Floor.Register("blue_tile", '=')
```



Alternatively, one may place specific tiles by giving their position
through the `Floor.PlaceAt` method.

```lua
Floor.Register("blood_splat_1", 'b')
Floor.Register("blood_splat_2", 'd')
Floor.PlaceAt('b', 0, 0)
Floor.PlaceAt('d', ROWS-1, COLS-1)
```

See [this file](https://github.com/MarvellousSoft/MarvInc/blob/f9105b277d116095294797adc1c6f9148a417819/marv/setup.lua#L137-L148) for some pre-existing tile colors. The constants `ROWS` and `COLS` are available in the level script and
returns the number of ROWS and COLS in the map.

Any unregistered characters are assumed to be empty and will not be
drawn.

### Invisible walls

Invisible walls are created through the `InvWall` namespace.

```lua
InvWall
  -- Functions
    InvWall.SetAll(str)  -- a representation of the invisible walls (string)
    InvWall.Wall(x, y)   -- create an invisible wall at (x, y)
    InvWall.NoWall(x, y) -- clear (x, y) of any invisible wall
```

Just like the floor layer, we represent invisible walls through a
string.

```lua
InvWall.SetAll("                     "..
               "   ***************   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   *             *   "..
               "   ***************   "..
               "                     ")
```

Positions marked with a ` ` indicate no invisible wall. A `*` creates an
invisible wall at the indicated position.

### The Objects Layer

The objects layer works in a similar fashion to the floor
layer.

```lua
Objects
  -- Functions
    Objects.SetAll(str)         -- the objects layer as a string representation (string)
    Objects.Register(obj, char) -- registers a character as an object
    Objects.PlaceAt(char, x, y) -- places an object of character type char at position (x, y)
```

The objects layer:

```lua
Objects.SetAll("---------------------"..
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
               "---------------------")
```

### Objects

An object is a representation of an in-game object. It is a
template of the real thing. We create objects by calling their
constructors.

#### Bucket

```
// A Bucket. Stores liquid dropable content.
Bucket {
    content - initial content of this bucket ['paint', 'water', 'empty']
    color   - color of contents ['white', 'black', ...] (optional)
}
```

See [here](https://github.com/MarvellousSoft/MarvInc/blob/dev/marv/lparser/parser.lua#L131) for a complete list of colors.

#### Lava

```
// Lava. It behaves just like real-world lava, in that if you throw water in it, it
// instantly becomes a solid piece of rock.
Lava {}
```

#### Console

```
// A Console object is a computer that allows either input and/or output.
Console {
    color - console color
    type  - type of console ['input', 'output', 'IO']
    preview_numbers - how many numbers in the console to preview (optional, defaults to 3)
    data - console input data (when type is 'output', data must be nil or not specified)
    dir - console's orientation ['north', 'east', 'south', 'west']
}
```

#### Wall

```
// A Wall
Wall {
    img - wall's image. If none is given, uses game's default wall image.
}
```

### Bot

The bot's starting position and orientation can be set through the `Bot`
namespace.

```lua
Bot
  -- Functions
    Bot.SetPosition(x, y) -- a table containing the initial position of the bot {x, y} (pair of int)
    Bot.SetOrientation(o) -- one of the following: 'north', 'east', 'south' or 'west' (string)
```

# Uploading a level to Steam Workshop

This only works in the Steam version of the game. To upload a level to Steam Workshop, it must be a level you created inside the `/custom` directory. An upload button next to your custom level will be available for uploading your level.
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