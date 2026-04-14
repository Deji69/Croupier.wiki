# Croupier Bingo

Croupier's Bingo mode provides interactive generation and tracking of bingo tiles. A bingo 'tile' is a square on the generated bingo board that can contain either an objective to be completed during the mission or a complication, which is a restriction on how you can play. You can choose which objectives and/or complications to focus on, with the goal of achieving a valid line on the board (5, 6 or 7 tiles in a row/column/diagonal, depending on board size) by the end of the mission.

## Bingo Board

There are 3 types of bingo board generations; Objectives, Complications and Mixed. The Objectives mode will only fill the board with objective tiles, the Complications mode will only fill the board with complication tiles and the mixed mode will use a random mix of both types of tiles.

Croupier also allows generation of different board sizes, from 3x3 to 7x7.

If Croupier is connected to the in-game mod, tiles will automatically have their states managed as actions are performed. You can also click any tile to manually toggle its state.

## Custom Bingo Cards

Like with roulette mode, you can open the edit window to edit a bingo card. This will allow you to change each tile to any of the tile types found within the configurations and valid for the currently selected mission.

<img width="586" height="450" alt="image" src="https://github.com/user-attachments/assets/2bb53c05-04dc-413b-8096-4dd49f4e93e6" />

Some tiles will be configured with default or random counts (e.g. collect N of a kind of item, do an action N times), but you can also configure the exact number using the inputs provided.

Croupier also offers the ability to copy and paste the resulting bingo to share with others. The output of the copy will be in plain text and can also be handwritten if you know what you're doing, then just pasted directly back into Croupier.

## Goal

Ultimately, the goal is up to you. Croupier has no rules and is just a tool for the generation and live in-game tracking of bingos. Typically, the aim of Hitman bingo is to achieve a complete line in any direction (e.g. 5 tiles in a row for a 5x5 board), either horizontally, vertically or diagonally. You may also wish to try to make the entire board green or can come up with your own rules.

The status of each tile can be unhighlighted, highlighted red or highlighted green. A tile is considered achieved if it is green. If a tile is red, then it is failed and cannot be turned green until a restart. An unhighlighted tile may turn green at the end of the mission if it is a complication tile which was not violated during the mission.

### Objective Tiles

Objective tiles will turn green once you manage to complete the task that the tile is tracking. Usually this requires performing some kind of action, possibly multiple distinct times.

### Complication Tiles

Complication tiles will turn red if you do an action that the task is restricting. In some cases you may be able to do the action, but only up to a certain number of times. If the tile is red, it can never become green or unhighlighted again during the run, and thus won't contribute to scoring a line.

## Configuration

Croupier provides full configurability of bingo tiles. Nothing is baked into the app - every tile available in bingo mode is fully produced by configuration. Configuration largely depends on specifying triggers that recognise when certain in-game events have occurred.

In order to figure out the game event information needed to configure a trigger, you can add `debug = true` to the `croupier.ini` file alongside the `Croupier.dll` mod in the `Retail\mods` folder. This will enable a new 'Debug' UI option in the mod. With this enabled, Croupier will print all the event information it captures to the ZHM console, which you can view via the ZHM UI. For even easier debugging, you can use a debug build of the ZHM SDK, which will create an external console window, from which you can copy relevant information to your clipboard.

Overall, this is quite an advanced procedure.