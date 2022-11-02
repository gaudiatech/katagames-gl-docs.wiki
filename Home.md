# KATA.GAMES - Welcome to offical wiki

_NEW in October 2022: pre-alpha 0.1.4 is out!_


## Q. and A.

Below you will find tips and tricks so you can easily explore our tech demo (it's a pre-alpha version!)

### [Q] are there instructions for each portal?

Sorry, not for the moment! But we're working on it. In the near future, the goal will be to have a short tutorial in each and every game. Most games can be stopped by pressing ESCAPE.

In the meantime, here a few hints:

* `zombies`: sorry this game cartridge is really raw and unfinished! You should'nt be playing this just yet. It is published just to provide testers with a glimpse of what the future of Kata.Games holds for you... If you still want to test it a bit and promise that you won't be frustrated, well current keys are: C(change weapon), SPACE(shoot), X(plant bomb, once you found one)

* `tetrav`: it's a clone of tetris but with a twist. In the menu, select play using arrow keys+enter or the mouse. During game you can use all four arrow keys, and SPACEBAR to speed up (tetromino instant fall). It includes one different shape that is difficult to use, but also one rule that makes the game easier: every 10 lines or so, you get the "avalanche" special event. This will tamp all your tetrominoes and send your score to new heights! The goal of this game is obviously reach the highest score.

* `colordigger`: can be played using the mouse only+ LMB(left mouse button). The goal here is to create the biggest "blobs" of a same color by using gravity, then click the large blob to make it disappear. The larger the blob, the more points you receive at once. The goal is to reach the highest score

* `asteroTempl`: this game is unfinished but can already be used. The goal is to shoot all asteroids as fast as possible. Use arrow keys +space to shoot.

* `flappy`: it's just a flappy bird clone. Use the mouse click (right button) to fly, and try to overcome as many obstacles as you can!


### [Q] where am I supposed to find the tech demo KATA.GAMES anyway?!

* The url [https://kata.games](https://kata.games) takes you directly to the demo.

Don't worry if it takes some time to load. It should work it has been tested many times. Using a fast browser is important for good results. Testing with Chrome is recommended (speed, compatibility, ...). Also there are a few known bugs. If nothing happens when you load the website, try upgrading your browser to the latest version. Thanks.

### [Q] is there a way to view the FULL, dynamic list of all games that are available?**

* Yes, simply click the [handy link](https://kata.games/list) to request the list directly from our server API. It's in raw format but it's the most accurate list you can get.


### [Q] why is this software considered "innovative"?**

_Let's conduct an experiment:_
1. open the niobepolis terminal by pressing F2 for example
1. type `edit flappy` and confirm your choice by typing `yes`
1. by using Kata.Games, not only can you play games... You can also edit and create them on-the-fly!
The only limit of this virtual world is your imagination and your level of commitment as a Builder.
What you've seen here is only the beginning!


### [Q] is it really necessary to walk from one game to the other?
* In theory yes, players sould walk. But since it's the pre-alpha (lags and bugs are still present) you can just use the `niobepolis terminal`. To do so, either walk to a terminal entity (there are several of 'em scattered around the map) or even faster: press F2.


### [Q] what if my question is not listed below/I want to talk about the project?**
Feel free to join our Discord! It's hands-down the best solution if you wish to learn and/or join our community!
 [Link to join the DISCORD](https://discord.gg/SHdJhcWvQD)


### [Q] is there a way to create my own game and add it to this world?

* Of course! That's the whole point! But right now KATA.GAMES is in pre-alpha phase so it's still a bit tricky. In particular **we greatly lack documentation/tutorials**.
To create your own game cartridge you can copy one that exists and change its content.
In the console you can write:
`clone mousetester myCartridgeName`
then, `edit myCartridge name`.
While in the editor if you press `Ctrl+S` this will "push" your work to the server. It's important to verify that your script has no bugs before you exit the editor (otherwise it may crash the software and you would have to reload via F5/reload web page).
To verify that you have no bugs, you can preview execution of your cartridge by pressing `Ctrl+L`  
At anytime you can exit the editor by pressing ESCAPE.  
When you're done teleport to your game like it's done usually by typing `tp myCartridgeName`.  

You can also find some information here:
 [doc](https://kata.games/developers). This was the documentation for the old SDK. Unfortunately as of today, it is very outdated.

### [Q] how am I supposed to use the code editor?

* shortcuts are: Ctrl+S: save file, Ctrl+L: run code in debug mode (this avoids crashing the app)  
to split your large file into smaller parts you can add a special comment line: `# >>>mychunk.py` then run code with Ctrl+S,Ctrl+L. This will split your large file.

### [Q] I am stuck in the editor because I have too many tabs (pseudo-files) in my program, what can I do?

* Since you cannot click on all tabs (no scrolling implemented yet),
you can still cycle through the tab set by using the Ctrl+D shortcut.


### [Q] I know I can see the source-code of niobepolis, but can I see it in a real IDE?**

* There [you go](https://github.com/wkta/unstable-niobe/blob/main/niobepolis/mashup.py)
beware this one may be outdated, too.

## Wanna contribute?

You can help us to improve KATA GAMES and its documentation if you like the project.
With you help, it can become fully operational **MUCH FASTER**
Feel free to contact the project lead: moonb3ndr#7412

## Further info

* Where do portals lead? You can get [an accurate answer but in a raw format!](https://kata.games/portals.php)
