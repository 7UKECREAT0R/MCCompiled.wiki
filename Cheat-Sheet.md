# Complete Statement Cheat Sheet
## Argument Types
`<any: ___>` - Anything goes.<br />
`<string: ___>` - Any text, but if it has spaces, it must be surrounded in "quotations" <br />
`<fstring: ___>` - Same as string literal but can contain in-game variables by wrapping them in {brackets}. <br />
`<identifier: ___>` - An identifiable name. Does not need quotes and cannot contain spaces/special characters. <br />
`<int: ___>` - Any integral value. <br />
`<number: ___>` - Any decimal or integral value. <br />
`<pos: ___>` - A location in the world that can be either direct or relative. e.g. 2, -999, ~10, ^58 <br />
`<operator: ___>` - Any comparison operator: <, <=, ==, !=, >=, or >. <br />
`<selector: ___>` - Any target selector: @a, @s, @e, or @p. Optionally with regular minecraft selectors: e.g., [type=Zombie] <br />
`<direction: ___>` - A local direction relative to an entity: up, down, left, right, forward, backward. <br />
`<gamemode: ___>` - Any player gamemode. adventure, creative, or survival. <br />
`<enchantment: ___>` - Any enchantment name. (e.g., sharpness) <br />
`<struct: ___>` - Any user-defined struct name. <br />
`<var: ___>` - Any user-defined variable (not preprocessor). <br />

## Preprocessor
*Variables* <br />
`$var` `<identifier: variable>` `<any: value>` - Set a preprocessor variable. <br />
`$inc` `<identifier: variable>` - Increment preprocessor variable. (Add 1) <br />
`$dec` `<identifier: variable>` - Decrement preprocessor variable. (Subtract 1) <br />
`$add` `<identifier: variable>` `<any: value>` - Add to preprocessor variable. <br />
`$sub` `<identifier: variable>` `<any: value>` - Subtract from preprocessor variable. <br />
`$mul` `<identifier: variable>` `<any: value>` - Multiply preprocessor variable. <br />
`$div` `<identifier: variable>` `<any: value>` - Divide preprocessor variable. <br />
`$mod` `<identifier: variable>` `<any: value>` - Modulo preprocessor variable. <br />
`$pow` `<identifier: variable>` `<any: power>` - Raise preprocessor variable to a power. Note that powers <1 are not supported. <br />
`$swap` `<identifier: a, b>` - Swap the values of two preprocessor variables. <br />
`$strfriendly` `<identifier: variable>` `<identifier: dst>` - Convert the text of a variable to a user-friendly name (stored in dst). <br />
`$strupper` `<identifier: variable>` `<identifier: dst>` - Convert the text of a variable to all uppercase (stored in dst). <br />
`$strlower` `<identifier: variable>` `<identifier: dst>` - Convert the text of a variable to all lowercase (stored in dst). <br />

*Logic* <br />
`$repeat` `<int: amount>` - Repeat following block/statement x times. <br />
`$repeat` `<int: amount>` `<identifier: i>` - Repeat following block/statement x times, holding the current iteration in a variable. <br />
`$if` `<identifier: name>` `<operator: comparison>` `<any: other>` - Preprocessor if-statement. <br />
`$else` - Preprocessor else-statement. <br />

*Other* <br />
`$include` `<string: file>` - Include another MCC file. <br />
`$log` `<string: text>` - Log to the console. <br />

## Minecraft
*Actions* <br />
`mc` `<string: command>` - Append Minecraft command manually. <br />
`select` `<selector: selector>` - Set the selection base for proceeding commands. <br />
`select` `<string: name>` - Shorthand for @e[name="name"]. Optionally use the format `"name:type"` to set both at once.<br />
`tp` `<pos: x, y, z>` `[pos: ry, rx]` - Teleport the selected entities to a position; optionally with rotation.<br />
`tp` `<selector: other>` - Teleport selected entities to another entity. <br />
`tphere` `<selector: entity>` `[pos: offsetX, offsetY, offsetZ]`- Teleport entities to the selected entity, optionally offset. <br />
`move` `<direction: dir>` `<number: amount>` - Move the selected entities in a direction relative to where they're facing. <br />
`face` `<pos: x, y, z>` - Faces the selected entities towards a position. <br />
`face` `<selector: entity>` - Faces the selected entities towards another entity. <br />
`facehere` `<selector: entity>` - Faces another entity towards the selected entity. <br />
`rotate` `<int: ry>` `[int: rx]` - Rotates the selected entity relative to its current rotation. <br />
`block` `<string: block>` `<pos: x, y, z>` `[int: data]` - Set a block at a position. <br />
`block` `destroy` `<string: block>` `<pos: x, y, z>` `[int: data]` - Set a block at a position, destroying the old one. <br />
`block` `keep` `<string: block>` `<pos: x, y, z>` `[int: data]` - Set a block at a position, destroying the old one. <br />
`fill` `<string: block>` `<pos: x1, y1, z1, x2, y2, z2>` `[int: data]` - Fill an area with blocks. <br />
`fill` `destroy` `<string: block>` `<pos: x1, y1, z1, x2, y2, z2>` `[int: data]` - Fill an area with blocks, destroying the old ones. <br />
`fill` `keep` `<string: block>` `<pos: x1, y1, z1, x2, y2, z2>` `[int: data]` - Fill an area with blocks, but keep existing blocks. <br />
`fill` `hollow` `<string: block>` `<pos: x1, y1, z1, x2, y2, z2>` `[int: data]` - Fill an area with blocks, hollowing the inside. <br />
`fill` `outline` `<string: block>` `<pos: x1, y1, z1, x2, y2, z2>` `[int: data]` - Fill just an outline with blocks. <br />
`scatter` `<string: block>` `<int: percent>` `<pos: x1, y1, z1, x2, y2, z2>` `[string: seed]` - Scatter an area with blocks randomly. <br />
`replace` `<string: src>` `[int: srcData]` `<pos: x1, y1, z1, x2, y2, z2>` `<string: dst>` `[int: dstData]` - Replace src blocks with dst in area. <br />
`kill [selector: others]` - Kill the selected entities or optionally other entities. <br />
`remove [selector: others]` - Immediately remove this entity or optionally other entities from the world. <br />

*Textual* <br />
`globalprint` `<fstring: text>` - Print a message in chat to the whole game. <br />
`print` `<fstring: text>` - Print a message in chat to the selected entity/player. <br />
`globaltitle` `times` `<int: in, stay, out>` - Set the timings, in ticks, for the next title appearance for all players. <br />
`globaltitle` `subtitle` `<fstring: text>` - Set the subtitle for the next title appearance for all players. <br />
`globaltitle` `<fstring: text>` - Show a title to all players. Applies subtitle and times if set. <br />
`title` `times` `<int: in, stay, out>` - Set the timings, in ticks, for the next title appearance for the selected players. <br />
`title` `subtitle` `<fstring: text>` - Set the subtitle for the next title appearance for the selected  players. <br />
`title` `<fstring: text>` - Show a title to the selected players. Applies subtitle and times if set. <br />
`globalactionbar` `times` `<int: in, stay, out>` - Set the timings, in ticks, for the next actionbar appearance on all players. <br />
`globalactionbar` `<fstring: text>` - Show an actionbar to all players. <br />
`actionbar` `times` `<int: in, stay, out>` - Set the timings, in ticks, for the next actionbar appearance on the selected players. <br />
`actionbar` `<fstring: text>` - Show an actionbar to the selected players. <br />

*Variables* <br />
`define` `<string: name>` - Define an integer variable. (default) <br />
`define` `int` `<string: name>` - Define an integer variable. <br />
`define` `decimal` `<int: precision>` `<string: name>` - Define a decimal variable with precision. <br />
`define` `bool` `<string: name>` - Define a boolean variable. <br />
`define` `time` `<string: name>` - Define an int variable which fstring's to a MM:SS representation. <br />
`define` `<struct: structure>` `<string: name>` - Define a variable from a struct. <br />
`init` `<var: variable>` - Initialize a variable to 0 if the selected entity doesn't have it set. <br />

*Logic* <br />
`if` `<var: name>` `<operator: comparison>` `<any: other>` - Variable if-statement. <br />
`if` `block` `<pos: x, y, z>` `<string: block>` `[int: data]` - Check if a block exists at a position. <br />
`if` `near` `<pos: x, y, z>` `<int: radius>` `[int: minRadius]` - Check for selected entities in spherical area. <br />
`if` `inside` `<pos: x, y, z>` `<int: sizeX, sizeY, sizeZ>` - Check for selected entities in cubic area. <br />
`if` `type` `<string: type>` - Check if the selected entity is of a type. <br />
`if` `family` `<string: family>` - Check if the selected entity is in an entity family. e.g. "monster" <br />
`if` `tag` `<string: tag>` - Check if the selected entity is tagged. <br />
`if` `mode` `<gamemode: mode>` - Check if the selected player is in a certain gamemode. <br />
`if` `mode` `<int: mode>` - Check if the selected player is in a certain gamemode using an integer instead. <br />
`if` `level` `<int: min>` `[int: max]` - Check if the selected player is within a certain level range. <br />
`if` `name` `<string: name>` - Check for selected entities that have a certain name. Both players and nametagged entities work. <br />
`if` `limit` `<int: amount>` - If you have multiple entities selected, limit the selection count. <br />
`if` `not` `...` - Invert any of the above if-statements. <br />
`if` `...` & `...` - Adds extra conditions as long as you keep adding & <br />
`else` - Else-statement. Checks the inverse of the last if-statement. <br />
`halt` - Halts execution of the function and all parent functions immediately. <br />

## Builders
Builders are used when commands take in more complex arguments or allow multiple types of the same argument. The statement begins with traditional required and optional arguments; after that, you can begin adding the builder values. <br />

`give` `<string: item>` `[int: amount]` `[int: data]` - Give the selected player an item. <br />
>    `keep` - This item should be kept in the player's inventory after death. <br />
>    `lockinventory` - This item cannot be removed from the player's inventory. <br />
>    `lockslot` - This item cannot be moved from its slot or removed in any way. <br />
>    `canplaceon:` `<string: block>` - This item can be placed on a certain block in adventure mode. <br />
>    `candestroy:` `<string: block>` - This item can destroy a certain block in adventure mode. <br />
>    `enchant:` `<enchantment: type>` `<int: level>` - This item should be enchanted. <br />
>    `name:` `<string: name>` - This item should have a custom name. <br />

## Macros
`$macro` `<identifier: name>` `<any: args...>` <br />
Macros allow you to define a set of commands that can be "pasted" anywhere. Its arguments are passed as preprocessor variables. This is treated as either a definition or a call depending on if there's a block following it. Macro definition example shown here:
```
$macro wall size {
    fill bricks ~ ~ ~ ~$size ~$size ~
    print "Spawned Brick Wall!"
}
```
Calling this macro will create a 20x20 brick wall:
```
$macro wall 20
```

## Functions
`function` `<identifier: name>` `<identifier: args...>` - Define a function indicated by the following block. <br />
`return` `<any: value>` - Set the return value for this function when it ends. <br />

Functions are almost exactly the same as in any other language. You can define a function with a set of arguments to be passed in through scoreboards; then you can call them by inputting scoreboard values. The advantage of functions over macros is that the state can change, rather than being compiled once. Functions can also return values back to the location it's called at. An example of how to construct a function is shown here:
```
function heaven {
    tp ~ ~100 ~
    block glass ~ ~-1 ~
    print "Welcome to Heaven"
}
function square x {
    return x * x
}
function min x y {
    if x < y {
        return x
    } else {
        return y
    }
}
```
To call a function, just type the name and its parameters, if any. Parameters are separated by spaces. Function parameters must be `int`eger types. It's not that this is a technical limitation, it's just that there's no way to know at the time of writing the function what type of variables will be passed in. If you are ever affected by this limitation, you can always just reference already defined variables since there is no concept of scope in MCC.
```
heaven()
square(7)
min(20 7)
```
NOTE: Calling `return` _does not stop_ the execution of the function! It simply _sets the return value_ for when the function ends.