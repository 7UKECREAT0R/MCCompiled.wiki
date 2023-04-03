![banner-thin-dark](https://user-images.githubusercontent.com/43343249/229573375-9fd33031-d69b-4261-a71c-00a8dfe6634b.png)

# Welcome to the Wiki!
If you're looking for a list of all the commands and features, see the [Cheat Sheet](https://github.com/7UKECREAT0R/MCCompiled/wiki/Cheat-Sheet)!

# Beginners
Thanks for checking out MCCompiled. To begin, grab a copy of the [installer](https://github.com/7UKECREAT0R/MCCompiled/raw/main/mc-compiled-installer.zip) or manually set up the latest [precompiled binary](https://github.com/7UKECREAT0R/MCCompiled/releases/latest). Once you've done that, head over to the [100% Online IDE](https://lukecreator.dev/mccompiled/editor.html) or boot up your text editor of choice. If you prefer to use Notepad++, you can generate a language file for it by running `mc-compiled --syntax udl2`.

# Manual Installation
If you don't wish to use the installer (dang), you can set up MCCompiled manually. Extract the pre-compiled zip file where you want it, and add the directory to your Windows PATH environment variable. Once you're done with that, restart any terminals. Open an administrator command prompt and run `mc-compiled --protocol` to register the server launch protocol with your computer. If you wish to uninstall, run `mc-compiled --protocol_remove`, remove the PATH entry, and delete the folder.

# Connecting the IDE
Hit "Connect" in the IDE. It will try to find an MCCompiled language server running on your computer. If it can't find one, it will prompt if you would like to open it. Click "Yes," confirm it in your browser, and now you can press "Connect" without issue! You'll immediately notice that all the code you write is fully error checked. The `SAVE` button will allow you to save your files to your machine, and the `LOAD` button allows you to load them back up. The `PROJECT NAME` field is literally the project name, and it will be the name of the folder that your BP/RP

# Hello Minecraft
Create your first hello world project by simply typing the following:
```js
print "Hello Minecraft!"
```
You can compile this from the IDE by pressing "Compile" and it will be outputted to a behavior pack with whatever your project name is in the com.mojang development folders. If you're compiling manually, you can run `mc-compiled -od <filename>` to compile to the development folders. You're good to go! Hop ingame, add the behavior pack in, and run the top level function (whatever your project name is) to see the result. From this point, compiling again and typing `/reload` is all that's needed to make a change.

# From Here...
See the [Cheat Sheet](https://github.com/7UKECREAT0R/MCCompiled/wiki/Cheat-Sheet) for all the current commands and how to use them, including some extra substance for language basics. Actual guides will be added here to the wiki soon.