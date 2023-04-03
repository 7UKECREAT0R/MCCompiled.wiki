The compiler alone works well, but there are a number of customization options available which you can use to better suit your uses. To specify these, place them in the command-line command after the file name. Remember that if your file name contains a space anywhere in it, you need to surround it in "quotations." This is an example using four arguments, one of which is shortened:
```
mc-compiled "file name.mcc" --option1 --option2 -o3 --option4
```


## Daemon: `-dm` `--daemon`
This option will continue running MCCompiled after the compilation has finished. It will watch the source file and will automatically recompile every time it's written to (e.g., saving the file with changes). This option should be used when code is in-development since it removes the step of compiling, and you can just go straight into Minecraft.


## Debug: `-db` `--debug`
At the cost of a bit of compile time, the debug option will visually print out the whole compilation process start-to-finish. It's useful for seeing why something may be going wrong, but it's mainly intended for working out bugs in the compiler itself.


## Decorate `-dc` `--decorate`
The decorate option will make the generated function files more human-readable by commenting the original code behind each outputted set of commands. The code is still sometimes hard to understand if you're not familiar with commands, but it does help make it more user-friendly.


## No-Pause `-np` `--nopause`
This option tells MCCompiled not to wait for user input before closing. It will always immediately close the command window once finished, rather than stalling for the user to read.


## Output Behaviors `-obp | --outputbp` `<directory>`
Output the behavior pack into a specific folder. Use `?project` to denote the project's name in your path.


## Output Resources `-orp | --outputrp` `<directory>`
Output the resource pack (if any) into a specific folder. Use `?project` to denote the project's name in your path.


## Output Development `-od` `--outputdevelopment`
Output straight into the development folders under `com.mojang`. The best option if you have a development environment.


## Preprocessor Variable `-ppv | --variable` `<name>` `<value>`
Set a preprocessor variable on the start of the program. This can be used to send in data from other programs. More than one PPV option can be specified, and the value can be either a boolean, float, integer, or defaults to string.


## Special Options
There are two special options as well that are used alone, without a source file.
- `mc-compiled --jsonbuilder` - Opens a basic GUI for constructing JSON rawtexts with minimal effort.
- `mc-compiled --manifest <string: name>` - Generates a behavior manifest file with a set project name.
- `mc-compiled --regolith` - Designed specifically for the regolith filter. **Replaces MCC files with their results, _deleting them permanently_.**
- `mc-compiled --search` - Search for MCC files and compile them all individually.
- `mc-compiled --server` - Runs the language server.
- `mc-compiled --protocol` - Installs the language server protocol URL.
- `mc-compiled --protocol_remove` - Uninstalls the language server protocol URL.
- `mc-compiled --info` - (1.10+) Displays version/executable info suitable to be read by other applications. Used by the installer to detect version.
- `mc-compiled --version` - User friendly version display.
