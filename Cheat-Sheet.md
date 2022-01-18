# Complete Statement Cheat Sheet
### Argument Types
`<any: ___>` - Anything goes. <br />
`<string: ___>` - A string literal surrounded in "quotations." <br />
`<int: ___>` - Any integral value. <br />
`<decimal: ___>` - Any decimal or integral value. <br />
`<operator: ___>` - Any comparison operator: <, <=, ==, !=, >=, or >. <br />
`<selector: ___>` - Any target selector: @a, @s, @e, or @p. <br />

### Preprocessor
`$var` `<string: variable>` `<any: value>` - Set a preprocessor variable. <br />
`$inc` `<string: variable>` - Increment preprocessor variable. (Add 1) <br />
`$dec` `<string: variable>` - Decrement preprocessor variable. (Subtract 1) <br />
`$add` `<string: variable>` `<any: value>` - Add to preprocessor variable. <br />
`$sub` `<string: variable>` `<any: value>` - Subtract from preprocessor variable. <br />
`$mul` `<string: variable>` `<any: value>` - Multiply preprocessor variable. <br />
`$div` `<string: variable>` `<any: value>` - Divide preprocessor variable. <br />
`$mod` `<string: variable>` `<any: value>` - Modulo preprocessor variable. <br />
`$repeat` `<int: amount>` - Repeat following block `amount` times. <br />
`$log` `<string: text>` - Log to the console. <br />
`$macro` `<string: name>` `<any: args...>` - Define/call a macro depending on if it's followed by a block. <br />
`$include` `<string: file>` - Include another MCC file. <br />
`$strfriendly` `<string: variable>` `<string: dst>` - Convert the text of a variable to a user-friendly name (stored in dst). <br />
`$strupper` `<string: variable>` `<string: dst>` - Convert the text of a variable to all uppercase (stored in dst). <br />
`$strlower` `<string: variable>` `<string: dst>` - Convert the text of a variable to all lowercase (stored in dst). <br />
`$if` `<string: name>` `<operator: comparison>` `<any: other>` - Preprocessor if statement. <br />
`$if` `<string: name>` `<operator: comparison>` `<any: other>` `&` `...` - Preprocessor if statement with multiple comparisons. <br />
`$else` - Preprocessor else. <br />

### Minecraft
`mc` `<string: command>` - Append Minecraft command manually.
`select` `<selector: selector>` - Set the selection base for proceeding commands.
