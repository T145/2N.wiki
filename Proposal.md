# Major Project Proposal
## Overview
* Name: 2^N
* Genre: Puzzle game
* Objective: Getting to a preset tile (2048 by default) through moving tiles and summing their numbers upon collision.
                                   
### Game Description
 When the game screen loads, you are greeted w/ a set grid based on whatever difficulty you set the game at. By default, the maximum winning tile is 2048 on a 3x3 grid. The goal of the game is to get the maximal tile value. Using the arrow or WASD keys, a player shifts tile around the board, adding values together upon tile collision.

## Game Details
### Game Play
The player moves the tiles around using arrow or WASD keys.

### Point System
Points are earned by colliding like tiles. Once these two colliding tiles are merged into one, the value of that tile is added to the total score.

### Levels
There can be a variety of difficulties, from 1024 to 8,192. The table below illustrates this concept:

| Highest Tile Size | Grid Size |
|-------------------|-----------|
1024 | 4x4
2048 | 4x4
4096 | 6x6
8192 | 6x6


### Controls
* Keyboard: Use the WASD or arrow keys to move tiles around the grid.
* Swipes and Figure Taps: Swipe in the direction of your choice to move the tiles around the grid in that direction.

### Technical Aspect
This game will run on Windows 10 and will have a GUI interface using Xamarin forms or a web-based medium. It will have a Home Screen to allow the user to select their game version and to load a game.  The home screen will also have buttons to a tutorial screen and a settings screen.



### Sketches
#### Title Screen
[[https://github.com/125HornetWay/2N/blob/master/wiki/title.jpg|alt=Title Screen Image]]

#### About Screen
[[https://github.com/125HornetWay/2N/blob/master/wiki/about.jpg|alt=About Screen Image]]

#### Game Screen
[[https://github.com/125HornetWay/2N/blob/master/wiki/grid.jpg|alt=Game Screen Image]]

#### Score Screen
[[https://github.com/125HornetWay/2N/blob/master/wiki/score.jpg|alt=Score Screen Image]]

 
## Features
### C-level
* Basic Functionality
    * Scores
    * Start screen
    * Difficulty levels
    * About screen
    * Sound effects
    * Game save/load from file
    * Cheat mode (Directly editing tile values)
    * High score
    * Basic game play
    * Help screen
### B-level
* Timing the game
* Animated tile movement
* Network multiplayer option
### A-level
* HoloLens version of the game 
### Bonus
* Dark theme
* Tile shapes
* Combo tiles
