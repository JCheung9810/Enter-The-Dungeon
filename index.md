---
layout: default
title: Enter The Dungeon
---
## About Me

I'm a Computer Science student interested in software development, 
problem-solving, and building interactive applications. I enjoy 
working on projects that challenge me to design systems, debug 
complex problems, and turn ideas into working software.

This project gave me the opportunity to apply my programming 
knowledge to a larger application, working with C++, game 
architecture, procedural generation, and independent systems 
that work together.

- [GitHub](https://github.com/JCheung9810)
- [LinkedIn](https://www.linkedin.com/in/jaden-cheung-702a6938b/)

---

## Project Overview

Enter The Dungeon is a top-down dungeon crawler inspired by games like Enter the Gungeon. Players fight their way through increasingly difficult dungeon floors, encountering different enemies, discovering weapons, and facing a challenging boss at the end of each floor. Each run features procedurally generated dungeon layouts, creating a different exploration and combat experience.

The project was developed in C++17 using Raylib, with a focus on building interconnected game systems, procedural generation, object management, and combat mechanics. Development involved designing and implementing the underlying systems that work together to create the overall gameplay experience.

LDtk was used to create and organize the individual room layouts, allowing me to focus on implementing the systems responsible for dungeon generation, room management, and gameplay.

---

## Dungeon

### Procedural Generation

This system forms the foundation of the game's level structure. The algorithm generates rooms alongside corresponding placeholder rooms, which represent potential locations where additional rooms can be placed. After placing a room, the algorithm checks for placeholders that overlap existing rooms and removes invalid placements, preventing rooms from generating on top of one another.

The generation process uses Manhattan distance to prioritize closer available placeholders, measuring distance through horizontal and vertical movement rather than diagonal distance. This helps maintain a more balanced dungeon layout by expanding outward from the existing structure.

Room types are selected using configurable probabilities, which can be adjusted depending on the floor. This allows the composition of the dungeon to vary between floors. The general room configurations include:

- Straight Ways

- Two-Way Splits (Turns)

- Three-Way Splits

- Four-Way Splits

Room generation continues until a specified maximum room limit is reached. Once this limit is reached, the algorithm selects the furthest available placeholder to determine the boss room entrance. A boss room, which is three times the size of a standard room, is then placed and connected to the dungeon.

The room limit accounts for special rooms as well as normally generated rooms. This includes the Spawn Room, Boss Room Entrance, Boss Room, and End Room (the exit).

### Room Design with LDtk

Individual rooms are designed using LDtk, a level editor. This allows me to visually construct room layouts, position walls, and create visual elements without having to manually hardcode their positions and dimensions.

LDtk exports level data in JSON format, which the game reads and processes to construct the rooms. It also supports custom objects and additional data that can be accessed by the game, allowing room-specific information to be defined directly within the editor.

Another advantage of using LDtk is the ability to create multiple themes and variations for each room type. This increases the variety of generated dungeons without requiring entirely new room-generation logic.

---

## Combat

### Enemy AI

### Enemy Spawning

### Projectile System

### Damage and Knockback


---

## Weapons and Items

### Weapon Management

### Weapon Configuration

### Item Interactions


---

## Technical Implementation


---

## Development Challenges


---

## What I Learned


