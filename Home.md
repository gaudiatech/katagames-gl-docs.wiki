# KATA.GAMES - Welcome to offical wiki

## Q. and A.

A few tips and tricks for the pre-alpha2:

_Where am I supposed to find the pre-alpha2 of KATA.GAMES anyway?!_

* [Here](http://metaverse.gaudia-tech.com), don't worry if it takes some time to load. This should work it has been tested many times. Use Chrome for better results (speed, compatibility...)

_Is there a way to view the FULL, dynamic list of all games that are available?_

* Yes, simply click this [handy link](https://metaverse.gaudia-tech.com/gamelist.php) to request the list directly from our. It's in raw format but it's the most accurate list you can get.

_Is it really necessary to walk from one game to the other?_

* In theory yes, but since it's the pre-alpha2 (lags and bugs are still present) you can just use the `niobepolis terminal`. To do so, either walk to a terminal (you cand find several scattered around the map) or even faster: press F2.

_Is there a way to create my own game and add it to this world?_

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

## Contribute

You can help us to improve KATA GAMES and its documentation if you like the project.
With you help, it can become fully operational **MUCH FASTER**
Feel free to contact the project lead: moonb3ndr#7412

## Reference /further info

* [information about teleporters](wiki/Teleporters)
