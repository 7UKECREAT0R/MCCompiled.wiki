This page will be all about technical information and extra stuff I want to talk about.

## Other Projects
> MCCompiled is the only open-source programming language for Minecraft Bedrock Edition. There will never be Java Edition support.

The existing standard compiler is [CommandLang](https://mcdevkit.com/) on the mcdevkit website. It is paid and closed source, but still an excellent language with pretty neat features. It doesn't really put focus into ease of use, but the feature-set is what makes CommandLang a pretty sweet tool.

There's a plethora of other Minecraft Command Compilers out there FOR Java Edition, and they all have their own quirks and features that make them each individually viable! The problem is that most of the time, these languages feel unnecessarily hard or tiresome and don't give out enough features to make them worthwhile using. They're still all **great** languages and if you use Java Edition but still want to use a command compiler, you should totally give them a try: <br /><br />
MCScript - https://mcscript.stevertus.com/ If you're looking for a solid standalone language for just commands. <br />
Smelt - http://smelt.gnasp.com/ For large mapmaking projects not using datapacks. <br />
Sandstone - https://www.sandstone.dev/ For large mapmaking projects using datapacks. <br />
Command Block Compiler - https://github.com/avere001/command-block-compiler Another command block only language. I like the syntax. <br />
CBL - https://github.com/simon816/Command-Block-Assembly This is amazing work. C++ Style language with no command-like statements. <br />

## Straight to MC
In my honest opinion, Minecraft Commands are high enough level such that there doesn't need to be IL, or any sort of assembly required for something like a MCFunction compiler. MCCompiled is immediately sent to commands without any in-between. The statements are built and processed smartly enough that there isn't any demand for a lower-level language to do all the work. 

## Stepping into Behaviors
I've also recently started using behavior packs. They're fun and very powerful to work with on Bedrock Edition, and I'm looking to integrate them into MCCompiled eventually in the future. There's already MCStructure generation present, but not actual behaviors.

## Framework
The application itself is written in .NET Framework and with enough work is extensible enough to build on top of like a DLL.

## Compilation Process
##### Tokenization
Compilation in MCCompiled is a four-step process. The first step is tokenization, in which the textual code is run through the `Tokenizer`. This creates a list of pre-parsed and identified tokens. These tokens are not yet context aware, but they provide information about the code without having to deal with whitespace, or unknown characters. Everything is also pre-parsed/formatted so it makes actually using the code much easier. 
##### Assembly
The next step is assembly. The tokens are looked over and 'assembled' into `Statement`s which are joined versions of each individual line. Statements come in a variety of forms and hold information like "How long is this block?" "What operation is being performed?" etc. After this process is done, you're left with a big set of Statements describing each action that is to happen.
##### Resolving/Squashing
Now the executor will begin to run the statements in order of top-to-bottom. Before it can do that, however, it needs to somehow change the tokens inside each statement such that they contain more useful and correct information. Preprocessor variable values, resolving struct names, variable names, and even merging intermediate operations. This is called the resolving/squashing process and it's what ensures you're able to, for example, pass `apples + 4` into a function. The 'resolving' part simply figures out what identifiers mean and how they're supposed to work.
##### Executing
Finally, the executor runs the statement, and it does all the work. This is the most active but most boring part of the process. This is when the actual MCCompiled commands get run, the preprocessor processes, and the files get written to.