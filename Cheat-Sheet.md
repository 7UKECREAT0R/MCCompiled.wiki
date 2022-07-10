
![wiki-cs](https://user-images.githubusercontent.com/43343249/156668840-083be21a-3f9c-4a4c-af59-e6d6dcf7ee29.png)

## Concepts
##### Comments
`// <text>` - Line comment. Must be at the start of the line and extends to the very end. <br />
`/* <text> */` - Multiline comment. Only ends when specified, not at the end of the line.

##### Code Block
Starts and ends with brackets, holding code inside:
```js
...
{
    // inside code block
}
```

## Argument Types
`<any: ___>` - Anything goes. <br />
> The any type is usually context aware and has common sense limits, however it is intended to be a wildcard. 

`<string: ___>` - Any text. <br />
> The string type can include preprocessor variables inside of it. It's recommended to always surround them in quotations. If you have one word, it's okay to not include the quotations, however sometimes the compiler will treat it as an identifier rather than a string.

`<fstring: ___>` - Formattable string. <br />
> The fstring is similar to the string but with one key difference: the output is going straight to JSON raw-text in Minecraft. This means you can include variable values or selectors by surrounding them in {brackets}. All variables have their own special way of displaying. For example, time variables behave the same as integers, except when they are printed in which the minutes and seconds are calculated. If you wanted to print the name of the nearest cow, you could write {@e[type=cow,c=1]}. If you wanted to print a variable, {variableName}!

`<identifier: ___>` - An identifiable name. <br />
> The identifier is any block of text not surrounded in "quotations" and not starting with $ (indicating a preprocessor variable). It usually indicates a setting for a command or a variable name. Allowed special characters include `#` `$` `_` and `:`

`<int: ___>` - Any integral value. <br />
> The integer is any positive or negative integral input is accepted here that falls into the 32-bit integer limit. Additionally, if you append the letter `s` to the number, it will convert it from seconds to Minecraft ticks. 'm' turns minutes to ticks, and 'h' hours to ticks.

`<number: ___>` - Any decimal or integral value. <br />
> The number can be any number, positive or negative, that fits inside a 32-bit floating point number. The same time-letter rules apply as the integer.

`<boolean: ___>` - `true` or `false` <br />
> The boolean simply specifies whether a value is true or false.

`<range: ___>` - A range of values. <br />
> Specifies an inclusive range of integers that can be inverted or be uncapped. Exactly the same as the regular Minecraft range argument. e.g. 3..999, 0..10, 50..100, !1, !9..100, !..3

`<pos: ___>` - A location in the world that can be either direct or relative.<br />
> Otherwise known as coord, this can be any number similarly to the two types above. Additionally, the coord can start with ~ or ^ to be relative coordinates. This type is the closest to regular Minecraft coordinates. e.g., 2, -999, ~10, ^58, ~-5.5

`<operator: ___>` - Any comparison operator: <, <=, ==, !=, >=, or >. <br />
> The operator is simply a comparison operator and can be any of the above options. It is used to compare two objects with each other.

`<selector: ___>` - Any target selector, or a managed entity. <br />
> The selector can be any vanilla Minecraft target selector. Selectors start with either @a, @s, @e, or @p. You can optionally provide extra inputs to the selector by using [] after it, same as vanilla Minecraft. e.g. @e[type=Zombie,name="Gerald",c=2]. Selectors can also be the names of any *managed entities* such as nulls. If a string is given, the string can be in the format `name`, `name:type`, or `:type` to be shorthand for a selector.

`<direction: ___>` - A local direction relative to an entity. <br />
> The direction is exclusively used with the `move` command to act as shorthand for `^a ^b ^c`. Valid options include `up`, `down`, `left`, `right`, `forward`, or `backward`.

`<gamemode: ___>` - Any player game-mode. <br />
> The game-mode is simply an identifier for a particular game-mode. Valid options include adventure, creative, or survival.

`<enchantment: ___>` - Any enchantment name. (e.g., sharpness) <br />
> The enchantment is just any enchantment identifier that is in the game.

`<struct: ___>` - Any user-defined struct. <br />
> This will be the name of any struct that you have defined using the `struct` command. Used in the `define` command for defining variables of the struct type.

`<var: ___>` - Any user-defined variable. <br />
> The var is just any reference to an existing variable that had been `define`d.

`<jsonaccessor: ___>` - A special format that allows "accessing" values in a JSON file. <br />
> The JSON surf format allows you to specify values from a JSON file and is exclusively used with the `$json` directive. The format is simply structured by separating the paths by either of the two delimiters: `,` or `/`. If you wanted to fetch the 3rd object under "names" you could do `"names/2"`. A couple other examples: `"gamemodes,ctf,hub_location"` `"gamemodes/bedwars/team_names/4"` etc. JSON is a very powerful tool for holding data that will be dynamically used at compile-time.

## Preprocessor
The preprocessor allows you to manipulate and create many commands at compile-time with ease. Preprocessor variables work similarly to regular variables (scoreboards), but these can hold as many values as you want. Preprocessor variables are denoted by `$variableName` and will expand to whatever tokens they're set to. Preprocessor variables can additionally hold selectors and coordinates for future use. <br />
##### Variables <br />
`$var` `<identifier: variable>` `<any: values...>` - Set a preprocessor variable. <br />
`$inc` `<identifier: variable>` - Increment all. (Add 1) <br />
`$dec` `<identifier: variable>` - Decrement all. (Subtract 1) <br />
`$add` `<identifier: variable>` `<any: values...>` - Add to preprocessor variable. <br />
`$sub` `<identifier: variable>` `<any: values...>` - Subtract from preprocessor variable. <br />
`$mul` `<identifier: variable>` `<any: values...>` - Multiply preprocessor variable. <br />
`$div` `<identifier: variable>` `<any: values...>` - Divide preprocessor variable. <br />
`$mod` `<identifier: variable>` `<any: values...>` - Modulo preprocessor variable. <br />
`$pow` `<identifier: variable>` `<any: powers...>` - Raise preprocessor variable to a power. Note that powers <1 are not supported. <br />
`$swap` `<identifier: a, b>` - Swap the values of two preprocessor variables. <br />
`$strfriendly` `<identifier: variable>` `<identifier: dst>` - Convert the text of a variable to a user-friendly name (stored in dst). <br />
`$strupper` `<identifier: variable>` `<identifier: dst>` - Convert the texts of a variable to all uppercase (stored in dst). <br />
`$strlower` `<identifier: variable>` `<identifier: dst>` - Convert the texts of a variable to all lowercase (stored in dst). <br />

##### Logic <br />
`$repeat` `<int: amount>` - Repeat following block/statement x times. <br />
`$repeat` `<int: amount>` `<identifier: i>` - Repeat following block/statement x times, holding the current iteration in a variable. <br />
`$if` `<identifier: name>` `<operator: comparison>` `<any: other>` - Preprocessor if-statement. <br />
`$else` - Preprocessor else-statement. <br />

##### Arrays
> NOTE: Array statements are intended for use on preprocessor variables that contain multiple values. <br />

`$len` `<identifier: variable>` `<identifier: dst>` - Stores the length of the array in dst. 1 if single value. <br />
`$sum` `<identifier: variable>` `<identifier: dst>` - Calculates and stores the sum of the values in dst. <br />
`$median` `<identifier: variable>` `<identifier: dst>` - Calculates and stores the middle value in dst.<br />
`$mean` `<identifier: variable>` `<identifier: dst>` - Calculates and stores the average of all the values in dst. <br />
`$iterate` `<identifier: variable>` `<identifier: current>` - Runs the following statement/block over each item in the array. <br />
`$get` `<identifier: variable>` `<int: i>` `<identifier: dst>` - Get a value at a certain index and store it in dst. <br />
`$json` `<string: file>` `<identifier: dst>` `<jsonaccessor: path>` - Load value/set of values from a JSON file. <br />

##### Other <br />
`$include` `<string: file>` - Include another MCC file. (kinda jank as of 1.0) <br />
`$log` `<string: text>` - Log to the console. <br />
`feature` `<feature>` - Enable a feature. See the wiki page on Features.

##### Built-in Variables <br />
There's also a set of built-in variables which are used by the compiler. You can read from and set these freely: <br />
`$minecraftversion` - The current Minecraft Version the compiler was built for. <br />
`$compilerversion` - The current compiler version. <br />
`$null` - If the null feature is enabled, this is the identifier of the null entity. <br />
`$_true` - The text that `true` boolean variables will print to. <br />
`$_false` - The text that `false` boolean variables will print to. <br />

## Minecraft
##### Actions <br />
`mc` `<string: command>` - Append Minecraft command manually. <br />
`select` `<selector: selector>` - Set the selection base for proceeding commands. <br />
`select` `<selector: selector>` `{}` - If block is right after select, only the code in the block will have that selection. <br />
`limit` `[int: amount]` - Limit the number of entities which are targeted. If amount is left empty, it will be reset. <br />
`tp` `<pos: x, y, z>` `[pos: ry, rx]` - Teleport the selected entities to a position; optionally with rotation. <br />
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
`kill` `[selector: others]` - Kill the selected entities or optionally other entities. <br />
`remove` `[selector: others]` - Immediately remove this entity or optionally other entities from the world. <br />
`clear` `[selector: others]` `[string: item]` `[int: data]` `[int: maxCount]` - Clear the selected entities, with filters. <br />
`damage` `<int: amount>` `[damage cause]` `[selector: blame]` - Damage the selected entity, optionally "blaming" a different entity. <br />
`damage` `<int: amount>` `[damage cause]` `[pos: x, y, z]` - Damage the selected entity, knocking away from a specific location. <br />
`effect` `clear` - Clear all effects from the selected entities. <br />
`effect` `<effect: effect>` `[int: seconds]` `[int: amplifier]` - Give an effect to the selected entities. <br />
`effecth` `<effect: effect>` `[int: seconds]` `[int: amplifier]` - Give a hidden effect to the selected entities. (particles off)<br />
`tag` `add` `<string: name>` - Tag the selected entities. <br />
`tag` `remove` `<string: name>` - Remove a tag from selected entities. <br />
`tag` `single` `<string: name>` - Set a 'singleton' tag on the selected entities. Will automatically remove tag from all other entities.

##### Explode
`explode` `[pos: x, y, z]` `[int: power]` `[int: delay]` `[boolean: fire]` `[boolean: breaks]` <br />
Creates an explosion. Defaults to executing at `~ ~ ~` with a power of 3, delay of 0, no fire, and breaking blocks enabled.
> NOTE: Requires exploders to be enabled at the top of the file using `feature exploders`.

##### Nulls
`null` `create` `<string: name>` `[string: class]` `[pos: x, y, z]` - Create a null at the specified position. <br />
`null` `single` `<string: name>` `[string: class]` `[pos: x, y, z]` - Create a null, only allowing one with that name. <br />
`null` `remove` - Remove the selected null. <br />
`null` `remove` `[string: name]` `[string: class]` - Remove all nulls with a name, optionally with class too.<br />
`null` `class` `<string: class>` - Set the selected null(s) class. <br />
`null` `class` `remove` - Remove class from the selected null(s).
> NOTE: Requires nulls to be enabled at the top of the file. See [nulls](https://github.com/7UKECREAT0R/MCCompiled/wiki/9.-Nulls). <br />
> NOTE: Null classes work similarly to tags and can be selected through if-statements.

##### Misc
`halt` - Halts execution of the function and all parent functions immediately. <br />

##### Textual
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
`say` `<string: text>` - Have the selected entities send a message in chat. <br />

##### Variables <br />
`define` `<string: name>` - Define an integer variable. (default) <br />
`define` `int` `<string: name>` - Define an integer variable. <br />
`define` `decimal` `<int: precision>` `<string: name>` - Define a decimal variable with precision. <br />
`define` `bool` `<string: name>` - Define a boolean variable. <br />
`define` `time` `<string: name>` - Define an int variable which fstring's to a MM:SS representation. <br />
`define` `<struct: structure>` `<string: name>` - Define a variable from a struct. <br />
`init` `<var: variables...>` - Initialize variable(s) to 0 if the selected entity doesn't have it set. <br />
> Note that you can define and assign a variable at the same time. e.g., `define int mana = 20` <br />

##### Logic <br />
`if` `<var: boolean>` - Check if a boolean variable is true. Can be inverted using "not". <br />
`if` `<var: name>` `<operator: comparison>` `<any: other>` - Variable if-statement. <br />
`if` `block` `<pos: x, y, z>` `<string: block>` `[int: data]` - Check if a block exists at a position. <br />
`if` `near` `<pos: x, y, z>` `<number: radius>` `[number: minRadius]` - Check for selected entities in spherical area. <br />
`if` `inside` `<pos: x, y, z>` `<int: sizeX, sizeY, sizeZ>` - Check for selected entities in cubic area. <br />
`if` `position` `<pos: x, y, z>` - Check for selected entities at specific position. <br />
`if` `position` `x` `<operator: comparison>` `<number: value>` - Compare the selected entity's x position. <br />
`if` `position` `y` `<operator: comparison>` `<number: value>` - Compare the selected entity's y position. <br />
`if` `position` `z` `<operator: comparison>` `<number: value>` - Compare the selected entity's z position. <br />
`if` `rotation` `x` `<operator: comparison>` `<number: value>` - Compare the selected entity's up/down rotation. <br />
`if` `rotation` `y` `<operator: comparison>` `<number: value>` - Compare the selected entity's left/right rotation. <br />
`if` `type` `<string: type>` - Check if the selected entity is of a type. <br />
`if` `family` `<string... families>` - Check if the selected entity is in an entity family. e.g., "monster" <br />
`if` `tag` `<string... tags>` - Check if the selected entity is tagged. <br />
`if` `mode` `<gamemode: mode>` - Check if the selected player is in a certain gamemode. <br />
`if` `mode` `<int: mode>` - Check if the selected player is in a certain gamemode using an integer instead. <br />
`if` `level` `<operator: comparison>` `<int: level>` - Compare the selected player(s) level. <br />
`if` `name` `<string: name>` - Check for selected entities that have a certain name. Both players and nametagged entities work. <br />
`if` `any` `<selector: entity>` - Run as the selected entity(s) if any entities are found that match the selector. <br />
`if` `count` `<selector: entities>` `<operator: comparison>` `<int: value>` - Compare the number of matched entities from a selector. <br />
`if` `item` `[range: quantity]` `<string: item>` `[itemslot: location]` `[int: slot]` `[int: data]` - Check if selected entity has an item.<br />
`if` `holding` `[range: quantity]` `<string: item>` `[int: data]` - Check if selected entity is holding an item.

Special if statements for testing null entities: <br />
`if` `null` `[string: name]` - Check for selected entities being a null; optionally testing for the null's name. <br />
`if` `class` `<string: class>` - Check for the selected nulls having a specific class.

If-statement modifiers: <br />
`if` `not` `...` - Invert any of the above if-statements. <br />
`if` `...` `&` `...` - Adds extra required conditions as long as you keep adding &. <br />
`else` - Else-statement. Checks the inverse of the last if-statement.

There are also additional modifiers which cannot be inverted but change how the statement evaluates. <br />
`if` `offset` `<pos: x, y, z>` - Offsets where the command(s) will be run in relation to each entity. Defaults to ~ ~ ~<br />

## Builders
Builders are used when commands take in more complex arguments or allow multiple types of the same argument. The statement begins with traditional required and optional arguments; after that, you can begin adding the builder values. <br />

`give` `<string: item>` `[int: amount]` `[int: data]` - Give the selected playe(r) an item. <br />
>    `keep` - This item should be kept in the player's inventory after death. <br />
>    `lockinventory` - This item cannot be removed from the player's inventory. <br />
>    `lockslot` - This item cannot be moved from its slot or removed in any way. <br />
>    `canplaceon:` `<string: block>` - This item can be placed on a certain block in adventure mode. <br />
>    `candestroy:` `<string: block>` - This item can destroy a certain block in adventure mode. <br />
>    `enchant:` `<enchantment: type>` `<int: level>` - This item should be enchanted. <br />
>    `name:` `<string: name>` - This item should have a custom name. <br />
>    `lore:` `<string: name>` - Add a line of lore. <br />
If you have your item set to `written_book` , you're able to use these options: <br />
>        `title:` `<string: title>` - Set the title of the book. <br />
>        `author:` `<string: author>` - Set the author of the book. <br />
>        `page:` `<string: page>` - Add a page to the book. use `\n` to add a new line to the page. <br />
If you're giving leather armor, you can dye it using: <br />
>        `dye:` `<int: red>` `<int: green>` `<int: blue>` - Dye the armor by setting 0-255 on the red, green, and blue values. 

## Macros
##### Syntax
`$macro` `<identifier: name>` `<any: args...>` <br />
##### Defining
Macros allow you to define a set of commands that can be "pasted" anywhere. Its arguments are passed as preprocessor variables. This is treated as either a definition or a call depending on if there's a block following it. Macro definition example shown here:
```js
$macro wall size {
    fill bricks ~ ~ ~ ~+$size ~+$size ~
    print "Spawned Brick Wall!"
}
```
##### Calling
Calling this macro will create a 20x20 brick wall:
```js
$macro wall 20
```

## Functions
##### Syntax
`function` `<identifier: name>` `<type, identifier: args...>` - Define a function indicated by the following block. <br />
`return` `<any: value>` - Set the return value for this function when it ends. <br />

##### Info
Functions are almost exactly the same as in any other language. You can define a function with a set of arguments to be passed in through scoreboards; then you can call them by inputting scoreboard values. The advantage of functions over macros is that the state can change during runtime, rather than being run once at compile-time. Functions can also return values back to the location it's called at, allowing for more efficient code.

##### Defining
Defining a function is as simple as starting with `function <identifier: name> <parameters>`. When defining function parameters, use the same format as defining variables. An example of how to construct three different functions is shown here:
```js
// Teleports the player to heaven literally
function heaven {
    tp ~ ~100 ~
    block glass ~ ~-1 ~
    print "Welcome to Heaven"
}
// Squares a 2-precision decimal number.
function square decimal 2 x {
    return x * x
}
// Return the smaller of two integer numbers.
function min int x int y {
    if x < y {
        return x
    } else {
        return y
    }
}
```
##### Calling
To call a function, just type the name and its parameters, if any. Parameters are separated by spaces.
```js
heaven()
square(7)
min(20 7)
```
> Calling `return` _does not stop_ the execution of the function! It simply _sets the return value_ for when the function reaches the end.

##### Defaults
Functions can also have default parameters that are considered "optional" to pass in. If you don't pass in that specific parameter, it will be set to the default value instead. To define a default parameter, postfix it with the assignment syntax. An example of a default parameter in a function is shown here:
```js
function useSpell int manaAmount = 5 {
    mana -= manaAmount
    print "You used a spell and it consumed {manaAmount} mana."
}
```
Now the parameter `manaAmount` will default to 5 if it's not specified. Now both of these usages are valid:
```js
// You used a spell and it consumed 5 mana.
useSpell()

// You used a spell and it consumed 12 mana.
useSpell(12)
```

## Structs
##### Info
Structs allow you to define a variable type which holds multiple variables inside of it, such as a color or position.

##### Defining
Struct statements must be followed by a block. Every statement inside the block is treated like a `define` statement without the keyword. so `define int score` would be written as `int score`.
```cs
struct color {
    int red
    int green
    int blue
}
```

##### Using
This example using `color` is a definition of structures that can later be used to define variables. Using `define` `<struct: structure>` `<string: name>` will allow this. Accessing a field of the variable is as simple as postfixing it with `:fieldName`. For example, using the `color` struct in code could look like this:
```cs
define color team
team:red = 30
team:green = 200
team:blue = 55
print "Your team color: {team}"
```