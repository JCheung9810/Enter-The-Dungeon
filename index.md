---
layout: default
title: Enter The Dungeon
---
## About Me

Hi, my name is Jaden Cheung and I'm currently pursuing a degree in Computer Science, with a particular interest in software engineering and developing practical applications. I enjoy working on projects that challenge me to design systems, debug complex problems, and turn ideas into working software.

This project gave me the opportunity to apply my programming knowledge to a larger application, working with C++, game architecture, procedural generation, and independent systems that work together.

- [GitHub](https://github.com/JCheung9810)
- [LinkedIn](https://www.linkedin.com/in/jaden-cheung-702a6938b/)

---

## Project Overview

Enter The Dungeon is a top-down dungeon crawler inspired by games like Enter the Gungeon. Players fight their way through increasingly difficult dungeon floors, encountering different enemies, discovering weapons, and facing a challenging boss at the end of each floor. Each run features procedurally generated dungeon layouts, creating a different exploration and combat experience.

The project was developed in C++17 using Raylib, with a focus on building interconnected game systems, procedural generation, object management, and combat mechanics. Development involved designing and implementing the underlying systems that work together to create the overall gameplay experience.

LDtk was used to create and organize the individual room layouts, allowing me to focus on implementing the systems responsible for dungeon generation, room management, and gameplay.

### Technologies Used

- C++17
- Raylib
- LDtk
- nlohmann/json
- Git/GitHub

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

Enemy AI was intentionally kept relatively simple to stay within the scope of the project. There are two primary enemy behaviors: ranged and melee.

Ranged enemies attempt to maintain a preferred distance from the player. If the player moves outside this range, the enemy adjusts its position to return to its preferred distance. However, ranged enemies continue attacking at their configured attack rate regardless of the player's distance.

Melee enemies instead move directly toward the player and attack once they are within a specified range.

Both enemy types have a configurable intelligence value that determines their ability to predict the player's movement. Higher intelligence allows enemies to lead their shots by predicting the player's future position, making their attacks more difficult to dodge.

### Enemy Spawning

Enemy properties and configuration are managed through JSON files. Each enemy has its own set of attributes, including health, movement speed, intelligence, weapon, size, minimum and maximum range, and texture information such as texture paths and animation frame counts.

This data is loaded once when the program starts and stored for reference whenever a new enemy is created. Separating enemy configuration from the spawning and behavior logic makes it easier to introduce new enemy types or modify existing ones without changing the underlying systems.

Floor-specific enemy selection is also managed through JSON. Each floor defines which enemies can appear and assigns spawn weights to determine their likelihood of being selected.

When a room is added, the game checks how many enemy spawn points are available and randomly determines the number of enemies to spawn, using the minimum and maximum enemy counts defined in the dungeon configuration. The spawning system then selects enemies using their assigned spawn weights and creates the corresponding enemies for the room.

Multiple enemies can be assigned to a single spawn point when the number of enemies exceeds the available spawn points. The system distributes enemies across the available points to keep their numbers relatively balanced. Rather than spawning all enemies simultaneously, they are introduced in waves, allowing the player to deal with groups of enemies over the course of the encounter.

### Projectile System

Projectiles use a simple square-shaped hitbox for collision detection. A more advanced hitbox system could be implemented in the future, but the simpler approach was sufficient for the scope and requirements of this project.

Projectile properties are controlled by the weapon that fires them. For example, each weapon defines properties such as projectile speed, size, texture, and starting position offsets. This allows different weapons to produce projectiles with different characteristics without requiring separate projectile logic for each weapon.

Once fired, a projectile continues moving until it collides with an object that supports projectile collision. These objects include players, enemies, walls, and certain environmental objects. Projectiles also have a limited lifespan to prevent them from remaining in the game indefinitely if they do not collide with anything.

Because walls are vertically projected to create the game's 2.5D appearance, their visual position does not always correspond directly to their collision area. To account for this, projectile collision is adjusted so that shots can pass through the lower portion of a wall and register collisions closer to its visual center. This helps make projectile impacts appear more consistent with the wall's rendered position.

Each projectile is also assigned a team based on who fired it. This prevents players and enemies from damaging themselves or other members of their own team.

### Damage and Knockback

The damage an enemy or player takes is determined by the projectile that hits them. This damage information originates from the weapon structure, which defines the projectile's damage value.

When an enemy is hit, the projectile is destroyed to prevent it from passing through and hitting multiple entities. Projectile penetration could potentially be added as a feature in the future.

When the player is hit, damage is applied and the player receives a brief period of I-Frames (Invincibility Frames). This prevents multiple consecutive hits in a short period, which could otherwise be game-ending, and gives the player a moment to escape danger. The player also visually blinks during this period to indicate that they are temporarily invulnerable.

The player can also dash or roll through projectiles, granting I-Frames during the first half of the dash duration. However, the player becomes vulnerable again during the second half. This prevents the dash from being abused as a completely risk-free escape mechanic. Additionally, the player is locked into the dash animation and cannot move or cancel the action until it finishes. This makes the ability rewarding when timed correctly, but potentially punishing when used carelessly.

When an enemy is hit, a knockback effect is applied. The knockback force is determined by the projectile's configuration, which originates from the weapon's JSON data. This effect briefly stuns the enemy, temporarily overriding its normal movement and attack behavior while pushing it in the direction the projectile was traveling upon impact. The stun pauses the enemy's attack timer without resetting its current AI state.

During the knockback effect, the enemy switches to a dedicated knockback animation state. This state initially flashes the enemy white to visually indicate that it has been struck, followed by a pushback animation that accompanies the knockback movement.

Rather than applying constant movement, knockback follows a decaying cubic function. Enemies initially receive the full knockback force, but gradually slow down over time as the effect decays, simulating friction. Once the knockback effect finishes, the enemy resumes its normal behavior.

---

## Weapons and Items

### Weapon Configuration

The weapon system is primarily driven by weapon JSON configurations. This information includes the name, type, textures, number of frames, size, audio, ammo, fire rates, fire modes, reload information, bullet spread, knockback force, and projectile information, such as damage and spawn positioning. These configurations allow for a multitude of possible weapons with relatively simple changes to the JSON files. There are separate configurations for player and enemy weapons to account for balancing differences and redundant information, such as HUD textures that are only necessary for player weapons.

Bullet spread is a unique configuration that allows bullets to deviate from their intended trajectory. For example, a bullet spread value of 5.0 allows a projectile to deviate by up to 5 degrees in either direction from its intended trajectory. This deviation originates from the barrel of the weapon, as specified by its projectile information.

This bullet spread configuration also affects weapons that fire multiple projectiles simultaneously, but in a different way. For example, both the player and enemy shotguns use a consistent projectile pattern rather than random deviations. The projectiles are evenly distributed across the specified bullet spread angle.

### Weapon Management

Players can hold up to 4 weapons by default, while enemies can only hold 1. Players can switch between their weapons, fire each according to its own configuration, and reload them individually. When a player attempts to pick up a weapon without having an available slot, they instead swap it with one of their currently held weapons. Weapon data is preserved during this process, meaning that ammunition counts and other weapon-specific information are retained when weapons are swapped.

The weapon management system retrieves weapons from the data loaded when the program first started. Rather than loading the JSON file every time a weapon is acquired, it performs a lookup using the weapon's name and returns the corresponding preloaded weapon data.

### Item Interactions

Currently, the only items that can appear are weapons, health items, and ammunition items.

As mentioned previously, weapons retain their individual data when swapped with ground weapons. When a weapon is picked up without swapping, the ground weapon is removed from the game.

The health items consist of half-heart and full-heart pickups. Both restore a specified amount of health but cannot restore the player beyond their maximum health. These items only appear as room-clear rewards or at boss entrances.

The ammunition items consist of the ammo box and spread ammo box. The ammo box (green) completely refills the ammunition of the currently equipped weapon. The spread ammo box (red) instead refills 50% of the currently equipped weapon's ammunition while also restoring 20% of the ammunition for all other weapons.

Although not technically an item, the staircase is another interactable object worth mentioning. It can only be found in the End Room, which becomes accessible after defeating the floor's boss. Interacting with the staircase takes the player to the next floor, regenerating the dungeon while increasing the maximum number of generated rooms by 2. Once the new dungeon is generated, rooms are assigned enemies using the updated enemy weights specified in the dungeon JSON configuration.

All interactable objects display a white glowing outline when the player is within interaction range. This provides visual feedback to indicate which objects the player can interact with.

---

## Development Challenges


---

## What I Learned


