![Deminer Adventure](![logo1](https://user-images.githubusercontent.com/46256203/79280337-6ad66200-7eb0-11ea-8fd5-385dc95d62a0.png))

# DEMINER ADVENTURE WIKI HOME

Here are some stuff about the Deminer Adventure Game.

# Goal of the game

The player goal is to discover the position of every single mine on a field.
The player wins the game when all tiles without a mine are discovered.
The player loss the game by walking or hitting a mine.

# Mecanisms

Minefield tiles are discovered when : 
* the player walk on it (just moving around)  
* the player hit a neighbour tile (left clic on it)

If a mine is revealed in any of this way, the mine "explodes" and the player loose the game.
He can restart same level by hitting enter ou restart button.

At any time during play or after a game is won or loss, the player can hit Escape key to return to the main menu

A timer starts when the first tile is discovered and stop when the player ends the game, regardless it is a victory or a defeat.

# Game Modes

Current game only embeds "Bordered field" game mode. More will come.

## Bordered field

The player is able to move around the minefield. Falling outside the borders will replace the player at the starting position, but, if started, will not restart game timer. Yes this is teleportation.

This game mode currently allow players to jump. Tile aren't discovered under player feet when jumping. Double jump isn't allowed.

This game mode is currently avalaible with 3 difficulty levels (was Windows Deminer defaults) : 
* Easy : 9 by 9 field, with 10 mines
* Normal : 16 by 16 field, with 40 mines
* Expert : 30 by 16 field, with 99 mines

# Aiming
During play, mouse cursor is disabled. Clics are made from the middle of the screen, at the viewfinder place. 

# Controls
## Keyboard Controls

Key(s)|Effect
------|-------
ZQSD|Moves player, hardcoded
ARROWS|Moves player
ESC|During play, abort game and leave to main menu
SPACE|Jump
F3|Toggles debug displayed (bottom right corner of the screen) for current game
TAB|Cancels autorestart if any is running

## Mouse controls

Action|Effect
------|------
Moving Mouse|player view control (Y axis), player body rotation (X axis)
Left Clic|Reveal the aimed node
Right Clic|Flag or unflag aimed node

## Joystick controls

Not yet implemented. Side effect of unity object in use only.

Action|Effect
------|------
Any directionnal arrow or analog stick|Moves player

## VR Controls

Not yet implemented neither tested. Pending.

# Where can I find the game ?

Currently not available to the public. It should be released at some stage on Steam for Windows & Mac plateform in early access.

# Bug report & feature request

Feel free to use [Issue tracker](https://github.com/vieuxfaco/demineradventurepublic/issues) for any bug reports, feature requests or suggestions.
