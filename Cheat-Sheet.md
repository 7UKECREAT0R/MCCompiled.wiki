# Complete Statement Cheat Sheet
## Argument Types
`<any: ___>` - Anything goes. <br />
`<string: ___>` - A string literal surrounded in "quotations." <br />
`<string: ___>` - Same as string literal but can contain in-game variables by wrapping them in {brackets}. <br />
`<int: ___>` - Any integral value. <br />
`<decimal: ___>` - Any decimal or integral value. <br />
`<operator: ___>` - Any comparison operator: <, <=, ==, !=, >=, or >. <br />
`<selector: ___>` - Any target selector: @a, @s, @e, or @p. <br />
`<entity: ___>` - Any entity selector object. ***to be documented*** <br />
`<struct: ___>` - Any user-defined struct name.
`<var: ___>` - Any user-defined variable (not preprocessor).

## Preprocessor
*Variables* <br />
`$var` `<string: variable>` `<any: value>` - Set a preprocessor variable. <br />
`$inc` `<string: variable>` - Increment preprocessor variable. (Add 1) <br />
`$dec` `<string: variable>` - Decrement preprocessor variable. (Subtract 1) <br />
`$add` `<string: variable>` `<any: value>` - Add to preprocessor variable. <br />
`$sub` `<string: variable>` `<any: value>` - Subtract from preprocessor variable. <br />
`$mul` `<string: variable>` `<any: value>` - Multiply preprocessor variable. <br />
`$div` `<string: variable>` `<any: value>` - Divide preprocessor variable. <br />
`$mod` `<string: variable>` `<any: value>` - Modulo preprocessor variable. <br />
`$strfriendly` `<string: variable>` `<string: dst>` - Convert the text of a variable to a user-friendly name (stored in dst). <br />
`$strupper` `<string: variable>` `<string: dst>` - Convert the text of a variable to all uppercase (stored in dst). <br />
`$strlower` `<string: variable>` `<string: dst>` - Convert the text of a variable to all lowercase (stored in dst). <br />

*Logic* <br />
`$repeat` `<int: amount>` - Repeat following block x times. <br />
`$if` `<string: name>` `<operator: comparison>` `<any: other>` - Preprocessor if statement. Followed by a statement or block. <br />
`$else` - Preprocessor else. <br />
`$macro` `<string: name>` `<any: args...>` - Define/call a macro depending on if it's followed by a block. <br />

*Other* <br />
`$include` `<string: file>` - Include another MCC file. <br />
`$log` `<string: text>` - Log to the console. <br />

## Minecraft
*Actions* <br />
`mc` `<string: command>` - Append Minecraft command manually. <br />
`select` `<selector: selector>` - Set the selection base for proceeding commands. <br />
`tp` `<decimal: x>` `<decimal: y>` `<decimal: z>` - Teleport the selected entities to a position. <br />
`tp` `<entity: other>` - Teleport selected entities to another entity. <br />
`face` `<decimal: x>` `<decimal: y>` `<decimal: z>` - Faces the selected entities towards a position.
`face` `<decimal: rotX>` `<decimal: rotY>` - Faces the selected entity at an angle.
`block` `<string: block>` `<int: x>` `<int: y>` `<int: z>` `[int: data]` - Set a block at a position.
`block` `destroy` `<string: block>` `<int: x>` `<int: y>` `<int: z>` `[int: data]` - Set a block at a position, destroying the old one.
`block` `keep` `<string: block>` `<int: x>` `<int: y>` `<int: z>` `[int: data]` - Set a block at a position, destroying the old one.


*Textual* <br />
`print` `<fstring: text>` - Print a message in chat to the whole game. <br />
`printp` `<fstring: text>` - Print a message in chat to the selected entity/player. <br />
`title` `times` `<int: in>` `<int: stay>` `<int: out>` - Set the timings, in ticks, for the next title appearance on the selected player. <br />
`title` `subtitle` `<fstring: text>` - Set the subtitle for the next title appearance on the selected player. <br />
`title` `<fstring: text>` - Show a title to the selected player, if any. Applies subtitle and times if set. <br />
`actionbar` `times` `<int: in>` `<int: stay>` `<int: out>` - Set the timings, in ticks, for the next actionbar appearance on the selected player. <br />
`actionbar` `<fstring: text>` - Show an actionbar to the selected player, if any. <br />

*Variables* <br />
`define` `<string: name>` - Define an integer variable. (default) <br />
`define` `int` `<string: name>` - Define an integer variable. <br />
`define` `decimal` `<int: precision>` `<string: name>` - Define a decimal variable with precision. <br />
`define` `bool` `<string: name>` - Define a boolean variable. <br />
`define` `time` `<string: name>` - Define an int variable which fstring's to a MM:SS representation.
`define` `<struct: structure>` `<string: name>` - Define a variable from a struct. <br />
`init` `<var: variable>` - Initialize a variable to 0 if the selected entity doesn't have it set. <br />

*Logic* <br />
`if` `<var: name>` `<operator: comparison>` `<any: other>` - If statement. Followed by single statement or block.
`else` - Else statement. Checks the inverse of the last if statement.
`halt` - Halts execution of the function.