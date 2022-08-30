# KATA.GAMES - Welcome to offical wiki

The pre-alpha 3 is out!


## Q. and A.

Below you'll find many tips and tricks for exploring the pre-alpha

**Where am I supposed to find the pre-alpha 3 of KATA.GAMES anyway?!**

* Click [here](http://kata.games) to play. Don't worry if it takes some time to load. It should work it has been tested many times. Using a fast browser is important for good results. Testing with Chrome is recommended (speed, compatibility...)

**Is there a way to view the FULL, dynamic list of all games that are available?**

* Yes, simply click this [handy link](https://kata.games/gamelist.php) to request the list directly from our server API. It's in raw format but it's the most accurate list you can get.

**How am I supposed to use the code editor?**

* shortcuts are: Ctrl+S: save file, Ctrl+L: run code in debug mode (this avoids crashing the app)  
to split your large file into smaller parts you can add a special comment line: `# >>>mychunk.py` then run code with Ctrl+S,Ctrl+L. This will split your large file.

**I am stuck because I have too many tabs in the editor what can i do?**

* Since you cannot click on all tabs, you can still cycle through the tab set by using the Ctrl+D shortcut.

**Is it really necessary to walk from one game to the other?**

* In theory yes, players sould walk. But since it's the pre-alpha (lags and bugs are still present) you can just use the `niobepolis terminal`. To do so, either walk to a terminal entity (there are several of 'em scattered around the map) or even faster: press F2.

**Why do you call this software "innovative"? This looks old/ ugly/ awkward**

* Well, let's conduct an experiment:  
(a) open the niobepolis terminal by pressing F2 for example  
(b) type `edit niobepolis` and confirm your choice by typing `yes`  
(c) press Ctrl+H to Toggle off the syntax highlighting feature, this improves the speed a lot. For long files it's required to disable the highlighting, for now  
(d) Now, how many games do you know are capable of showing their own up-to-date source-code during a live execution?  
Thanks to this technology, in the long run people will be able to code and create. The only limit will be their imagination. This is only the beginning!

**Is there a way to create my own game and add it to this world?**

* Of course! That's the whole point! But right now KATA.GAMES is in pre-alpha phase so it's still a bit tricky. In particular **we greatly lack documentation/tutorials**.
To create your own game cartridge you can copy one that exists and change its content.
In the console you can write:
`clone mousetester myCartridgeName`
then, `edit myCartridge name`.
While in the editor if you press `Ctrl+S` this will "push" your work to the server. It's important to verify that your script has no bugs before you exit the editor (otherwise it may crash the software and you would have to reload via F5/reload web page).
To verify that you have no bugs, you can preview execution of your cartridge by pressing `Ctrl+L`  
At anytime you can exit the editor by pressing ESCAPE.  
When you're done teleport to your game like it's done usually by typing `tp myCartridgeName`.  
Also, ask for help via our Discord! It's hands-down the best solution, you will learn a lot!
 [Link to join the DISCORD](https://discord.gg/UyCkFW7se6)

You can also find some information here:
 [doc](https://kata.games/developers). This was the documentation for the old SDK. Unfortunately as of today, it is very outdated.

**I know I can see the source-code of niobepolis, but can I see it in a real IDE?**

* There [you go](https://github.com/wkta/unstable-niobe/blob/main/niobepolis/mashup.py)
beware this one may be outdated, too.

## Contribute

You can help us to improve KATA GAMES and its documentation if you like the project.
With you help, it can become fully operational **MUCH FASTER**
Feel free to contact the project lead: moonb3ndr#7412

## Reference /further info

* [information about teleporters](wiki/Teleporters)
