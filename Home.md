# KATA.GAMES - Welcome to offical wiki

The pre-alpha 3 is out!


## Q. and A.

Below you'll find many tips and tricks for exploring the pre-alpha

**Where am I supposed to find the pre-alpha 3 of KATA.GAMES anyway?!**

* Click [here](http://kata.games) to play. Don't worry if it takes some time to load. It should work it has been tested many times. Using a fast browser is important for good results. Testing with Chrome is recommended (speed, compatibility...)

**Is there a way to view the FULL, dynamic list of all games that are available?**

* Yes, simply click this [handy link](https://kata.games/gamelist.php) to request the list directly from our server API. It's in raw format but it's the most accurate list you can get.

**Is it really necessary to walk from one game to the other?**

* In theory yes, players sould walk. But since it's the pre-alpha2 (lags and bugs are still present) you can just use the `niobepolis terminal`. To do so, either walk to a terminal (you cand find several scattered around the map) or even faster: press F2.

**Why do you call this software "innovative"? This looks old/ ugly/ awkward**

* Well, let's conduct an experiment:  
(a) open the niobepolis terminal by pressing F2 for example  
(b) type `edit niobepolis` and confirm your choice by typing `yes`  
(c) how many games do you know are capable of showing their own source-code during a live execution?  
In the long run people will be able to code and create. The only limit will be their imagination. This is only the beginning!

**Is there a way to create my own game and add it to this world?**

* Of course! That's the whole point! But right now KATA.GAMES is in pre-alpha phase so it's still a bit tricky to add a game. Indeed, the `clone` command is so bugged that it's out-of-order so you would need to start from scratch (almost). Also **we greatly lack documentation**.
In the console you can write:
`edit myCartridgeName`
then, while in the editor if you press `Ctrl+S` this will "push" your work to the server.
To verify that the script works you could start by replacing: `kengi.ImgBasedFont` (it is bugged)
by a regular `pygame.font.Font` object. The rest of the code remains unchanged. You can exit the editor by pressing ESCAPE,
then teleport to your game by typing `tp myCartridgeName`.

Just ask for help via our Discord! It's hands-down the best solution.
[discord.gg/nyvDpXebZB](https://discord.gg/nyvDpXebZB)

You can also find some information here: [doc](https://kata.games/developers) unfortunately as of today, it is very outdated.

**I know I can see the source-code of niobepolis, but can I see it in a real IDE?**

* There [you go](https://github.com/wkta/unstable-niobe/blob/main/niobepolis/mashup.py)


## Contribute

You can help us to improve KATA GAMES and its documentation if you like the project.
With you help, it can become fully operational **MUCH FASTER**
Feel free to contact the project lead: moonb3ndr#7412

## Reference /further info

* [information about teleporters](wiki/Teleporters)
