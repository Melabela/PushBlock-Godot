# PushBlock Game

A Push-Block (aka. [Sokoban](https://en.wikipedia.org/wiki/Sokoban)) game, made in Godot 4.  Sprites are drawn in Aesprite.


## Features

- Player (smiley) can only push boxes (red square-x)
- Rooms are built with enclosed wall areas
- Matching colored Gates, will only open when all switches of matching color are depressed.
- Counters `Steps Taken` & `Remaining Switches` are shown in top-left

## Code points

- Tiles are arranged in several TileMapLayers (Z from bottom to top):
  - Boundary _(not shown, but makes deep water impassable)_
  - Ground
  - RoomFloors
  - Walls _(collides with player & boxes)_
- Movement is intentionally blocky (move exactly 1 tile), because precision movement is important in Sokoban-style games
  - _(New in v0.4)_ If direction key is held down, Player will move in that direction across multiple tiles.
- Sprites are interactable things, like Player, Boxes & Switches
  - A Reset tile is provided (orange circular arrows), to avoid getting stuck.  Move onto it with Player to reset level.

## Examples

![Game view, on first level](_images/pushblock-level01.png)
