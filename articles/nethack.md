# NetHack

## Installation

1. Visit <http://www.nethack.org/v343/ports/download-mac.html#termlion>. If you want to figure out how to get there on your own...
	1. Google "nethack".
	2. Find your way to <http://www.nethack.org>.
	3. Click friend and enter.
	4. Find a link to download NetHack.
	5. Find a link to Mac binaries.
	6. We're looking for OS X Lion or higher.
2. Start the download system. It will take you to Sourceforge, the premier site for sharing source code and builds before GitHub got started. It's still one of the better ways to share builds ("binaries") and installers, while GitHub is probably better for managing source. At any rate, your download should happen automatically.
3. Find the `.dmg` file that you downloaded and mount it (open it).
4. Launch the installer (the `.pkg` file inside).
5. If your system's security takes issue with running this foreign thing, follow the instructions it gives for overriding it.
6. Use the wizard to install NetHack.

### Run NetHack

#### From the Terminal

You'll have to edit your $PATH variable in Bash so you can easily launch NetHack with the command `nethack` (that's something you can Google up, if you like).

#### As a stand-alone application

The `NetHackTerm` application will launch its own shell, and the only thing it does is run NetHack.

## Getting Started

The NetHack Guidebook, while it doesn't help you win the game, does tell you everything you need to know about how to play. A PDF version installed itself along with the game (it's in your Applications folder), or you can find an HTML verion here: <http://www.nethack.org/v343/Guidebook.html>.

Definitely read the Guidebook! Especially learn how to save and quit the game.

To get started, I recommend using a keyboard with a number pad to play, as the `yuhjklbn` controls are unintuitive. However, if you learn `yuhjklbn`, you can play NetHack on any keyboard. It's sort of like learning Vim&mdash;very difficult but so useful it's worth the pain.

After you get a hang of the controls and play a few levels, you'll probably want to change your game's option settings. The Guidebook can help you accomplish that, too. It will likely involve some shell scripting but is totally worth it.

## Tips and Tricks

The following is a collection of things our class has discovered about Nethack:

* Don't try to go down stairs while encumbered.
* You can drop rings down sinks to identify them, but then, of course, you lose them.
* You can dip scrolls in fountains to turn them into blank scrolls.
