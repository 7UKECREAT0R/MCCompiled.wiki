> **WARNING!**<br />
> This guide assumes you are somewhat familiar with Minecraft Commands.

In MCCompiled, "values" are the names for scoreboard objectives that have types. Most code in MCCompiled is built around values, so they are made to be easy to create and work with. Values are considered **run-time** objects, meaning that they are processed in game, while the code is running. Their results could be anything, depending on the state of the game.

# Types
Every value has a type. The one you are likely most familiar with is the `int`, or integer. Integers are the most simple value type, and work exactly the same to Minecraft scoreboard objectives. Math works as you would expect with them, and they are printed to raw-text as they are; no further modification is needed.

# Creating Values
To create a value, simply `define` it as follows:
```ts
define <type> <name>
```
Congratulations, you've created a value! There are a couple of unique types that can be used which will be discussed later. You can create as many values as you want, and their names have no limit on their length, unlike normal (pre 1.20) objectives.
```ts
define int score
```

# Using Values
Using values is super simple, and is called an **expression**. Expressions allow you to use values in your code for various things.

## Assignment
Assigning a value means setting it to some number, or another value. The equals sign `=` denotes an **assignment**. In order to assign a value, type the name of the value you want to assign, an equals sign, and then what you want it to be.
```ts
score = 0
```

## Math
Values are not very useful until you can do math with them. Thankfully, math is easy in MCCompiled, unlike with Minecraft commands. There are two different kinds of math operations you can perform. *Assignment*, and *non-assignment*. The difference between the two is that assignment math *assigns* the result to the left-hand side of the expression. Non-assignment math does not modify any values, it is up to you what to do with the result. Assignment math operators always include an equals sign, like `+=`, or `-=`. Non-assignment math operators **do not** include an equals sign, like `+` or `-`.

Consider these two examples that increase the player's score by 10. The first one uses assignment math, and the second one uses non-assignment math; however, both of them do exactly the same thing.
```ts
// Assignment math.
score += 10
```
```ts
// Non-assignment math.
score = score + 10
```

### Inline Math
You can do as many math operations on the same line as you want. This is called **inline math**, because it is all **in a single line**. Inline math always follows the order of PEMDAS, always starting with whatever is in parenthesis first, then moving on to multiplication/division, then addition/subtraction last. This adds a lot of versatility to values. In this example, the nearest 1000th value is calculated depending on the player's score.
```ts
define int scoreUntilNextLevel

scoreUntilNextLevel = ((score / 1000 + 1) * 1000) - score
```
We could even make the score-per-level its own variable, so that you could, for example, change the difficulty of the game!:
```ts
define int scoreUntilNextLevel
define int scoreBetweenLevels = 1000

scoreUntilNextLevel = ((score / scoreBetweenLevels + 1) * scoreBetweenLevels) - score
```


# Printing
Some commands implement "raw-text," such as `print`, `actionbar`, and `title`; However, the raw-text part of the commands don't work like Minecraft raw-text JSON. All raw-text inputs simply take a string input, which is just text surrounded by either 'single quotes' or "double quotes." When writing an input for a command that supports raw-text, you can insert a selector/value/other expression by surrounding it in {curly braces}. If you don't want an expression to be processed, simply start it with a backslash \\{like so}. The backslash will be omitted, and whatever is inside the curly braces will not be evaluated.

Here is an example of how to use expressions in the `print` command to make a personalized message!:
```ts
define int age
age = 18
print "My name is {@s} and I am {age} years old."
```
![ApplicationFrameHost_1dW0lPiWcK](https://user-images.githubusercontent.com/43343249/236920236-608c3704-6c1c-4030-85f6-0c02cb0d30b0.png)

# Compound Assignment
As fancy as that name sounds, this is actually quite a simple concept. You can assign values while defining them, just to save a little bit of extra space.
```ts
define int superNumber
superNumber = otherNumber * 2
```
This same code, but as compound assignment:
```ts
define int superNumber = otherNumber * 2
```

# Types
There's more than just a simple `int` type in MCCompiled! Each type has its own special use that makes your code more powerful, and easier to read. Types are automatically converted from one to another when the situation arises.

## Integers `int`
Integers can be any whole number between and -2,147,483,648 and 2,147,483,647. Integers most closely resemble normal Minecraft scoreboard objectives. The most versatile of all value types. When printed through raw-text, integers show up as-is with no processing.
```ts
// Define an integer value called "numberOfDeaths"
define int numberOfDeaths

numberOfDeaths = 142
print "You have died {numberOfDeaths} times."
```
![ApplicationFrameHost_UFrt5pQ6JO](https://user-images.githubusercontent.com/43343249/236948760-17d1afb1-4d28-4716-9010-bf04501d83e8.png)

## Decimals `decimal`
Decimal values can be parts of wholes, to a given precision. When defining a decimal number, a precision must be specified. The precision is how many digits there will be after the decimal point. For example, a precision of 2 would give you the ability to represent `3.14`. With decimals, your range is much more limited than with integers, but you gain the advantage of more precise numbers. When printed through raw-text, decimals will show up as expected. It requires your program to do a bit of extra processing before displaying it, though.
```ts
// Define a decimal value with a precision of 2 called "currentTime."
define decimal 2 currentTime

currentTime = 12.31
print "{currentTime} seconds remaining..."
```
![ApplicationFrameHost_8hXcfYJ4pK](https://user-images.githubusercontent.com/43343249/236948896-70bf8bfc-d526-468f-8f6d-87dbef42e14a.png)

## Booleans `bool`
Boolean values can either be `true` or `false`, like yes/no. They are used for representing a value that should only ever be one of those two states. When printed through raw-text, booleans expand to either "true" or "false" depending on their value. Booleans are good for making the purpose of a value more clear, as well as supporting extra features catered to them.
```ts
// Define a boolean value called "inCombat."
define bool inCombat

inCombat = true
print "Are you in combat?: {inCombat}"
```

#### Customization
Sometimes, you might want to change what boolean variables appear as. To do this, you can set the preprocessor variables `_true` and `_false` to the text you want. An example is shown here that makes booleans expand to "Yes!" and "No.":
```ts
$var _true "Yes!"
$var _false "No."
```

#### Comparison
Booleans have a nice convenient feature with comparison. To use them in a comparison, you do not need to add the comparison operator.
```ts
define bool canInteract

if canInteract {
    // ... do something ...
}
```
```ts
define bool onFire

if not onFire {
    // ... do something ...
}
```

![ApplicationFrameHost_JYsfA9CR0R](https://user-images.githubusercontent.com/43343249/236949449-0771cfb9-4287-46f7-85aa-2665cb0a1c59.png)

## Times `time`
In some cases you will have a value that represents some form of time, in ticks. This is where you can use the `time` type. A time value works the same as a regular integer in most cases, but has a couple of extra features that are detailed below. When printed through raw-text, time values are automatically calculated and displayed in the current time format.
```ts
// Define a time value called "gameTime."
define time gameTime

gameTime = 72s
print "Match time: {gameTime}"
```

#### Time Suffixes
When specifying a time raw, you need to use the number of ticks. For example, to specify 72 seconds, you can type `1440`. In order to specify bigger numbers more easily, you can use time suffixes. These are letters you can include after a number in order to multiply it into the number of ticks.
- `t` ticks, multiplies the number by 1.
- `s` seconds, multiplies the number by 20.
- `m` minutes, multiplies the number by 1200.
- `h` hours, multiplies the number by 72000.

When used with commands that have time inputs, the number is automatically balanced to match that time format. The `effect` command takes a seconds input, so if `48t` (ticks) was specified, it would automatically be converted/rounded to 2 to match the command's format.

To mix time suffixes, simply add them together using the addition (`+`) operator.
```ts
gameTime = 1m + 30s
```

#### Time Format
If you want to have a more specific time format, you can set the `_timeformat` preprocessor variable. The syntax for time format is very simple. The number of times a time suffix is given is equal to the number of trailing zeros that number will be given. The default time format is `m:ss`, which gives seconds one trailing zero if there is not two numbers to fill it, like with `4:03`. Some common time formats you can use are here, though note that they can be anything:
- `m:ss` The most common, minutes and seconds.
- `s` Just seconds alone.
- `h:mm:ss` Hours, minutes, and seconds.
- `mmm` Just minutes alone with up to 2 trailing zeros.
```ts
$var _timeformat "h:mm:ss"
```
Printing a time using "m:ss":

![ApplicationFrameHost_IcSJgVUG4L](https://user-images.githubusercontent.com/43343249/236952165-d7b13b12-4e60-4d63-ab7f-9ac776492a08.png)

# Clarifiers
When working with values, you might not always want to assign to the executing player/entity. You can think of values as being assigned to `@s`, unless specified otherwise. This is why you can **clarify** values using a **clarifier**. To write a clarifier, follow a value with `[square brackets]` and the selector of who (or what) you want to clarify it to. For example, to set the score of every cow in the game to 100:
```ts
score[@e[type=cow]] = 100
```
Clarifiers are not used very often, but cover all of the edge cases where you need to transfer values between different entities.

# Attributes
When the default behavior of values is not enough, you can apply attributes to them. Attributes can be applied to both functions and values, but only the ones supported with values are listed here.

## Global `global`
When a value is given the `global` attribute, it will never be attached to a specific entity. It will only ever be referred to through the global fake player, named `_`. If you attempt to clarify a global value, the program will not compile. Global values are useful for when you want a permanent value that is not player or entity specific, like a high-score.
```ts
// Define a global integer called "highScore."
define global int highScore
```

## MoLang Binding `bind`
Using the `bind` attribute, you can bind a value to certain MoLang queries. Most bindings come with pre-defined entities they attach to, but in cases where they don't, the entities can be manually specified.

[See a list of all currently implemented bindings you can use here.](https://github.com/7UKECREAT0R/MCCompiledSource/blob/master/mc-compiled/bindings.json)

```ts
define bool bind("query.is_sprinting") running 
define bool isInSchool

if running and isInSchool
    print "STOP RUNNING IN SCHOOL!"
```