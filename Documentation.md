## Project Description
ReonixeDungeons is a short, 2D-platformer Metroidvania type game inspired from Hollow Knight and Pixel Dungeon. It is developed using the Godot Game Engine. This project is licensed under the permissive [MIT License](https://mit-license.org/). Note that this license is subject to change.

## Project Features (Incomplete)
- Player movement and controls
- Health and Mana/energy system and various abilities
- Consumables and Inventory system
- A roster of enemies
- Levels, obstacles and interactable objects
- Save/Load and pause system
- In-game debugging console and FPS counter
- Bosses 

## General Architecture
The project is divided into several distinct folders, each with its own distinct purpose. It is designed to be modular, flexible, and easy to observe, modify and scale them.

### Scene structure and naming conventions
Most reusable objects in this project are created with consistent architecture. For example, the __Spider__ scene is stored in `scenes/enemies/Spider.tscn` and its script is stored in `scripts/enemies/Spider.gd`. This may not be the case for all objects and components, but this is generally how everything is structured. 

### Project Folders

**assets** -