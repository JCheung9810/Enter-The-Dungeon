---
layout: default
title: Enter The Dungeon
---

## About Me

Hi, my name is Jaden Cheung, and I'm currently pursuing a degree in Computer Science, with a particular interest in software engineering and developing practical applications. I enjoy working on projects that challenge me to design systems, debug complex problems, and turn ideas into working software.

This project gave me the opportunity to apply my programming knowledge to a larger application, working with C++, game architecture, procedural generation, and interconnected systems.

- [GitHub](https://github.com/JCheung9810)
- [LinkedIn](https://www.linkedin.com/in/jaden-cheung-702a6938b/)

---

## Project Overview

Enter The Dungeon is a top-down dungeon crawler inspired by games like Enter the Gungeon. Players fight their way through increasingly difficult dungeon floors, encountering different enemies, discovering weapons, and facing a challenging boss at the end of each floor. Each run features procedurally generated dungeon layouts, creating a different exploration and combat experience.

The project was developed in C++17 using Raylib, with a focus on building interconnected game systems, procedural generation, object management, and combat mechanics. Development involved designing and implementing the individual systems that work together to create the overall gameplay experience.

LDtk was used to create and organize individual room layouts, allowing me to focus on implementing the systems responsible for dungeon generation, room management, and gameplay.

### Technologies Used

- C++17
- Raylib
- LDtk
- nlohmann/json
- Git/GitHub

<img src="assets/images/MainDemo.png" alt="main demo picture" width="800">

---

## Dungeon

### Procedural Generation

This system forms the foundation of the game's level structure. The algorithm generates rooms alongside corresponding placeholder rooms, which represent potential locations for additional rooms. After placing a room, the algorithm checks for placeholders that overlap existing rooms and removes invalid placements, preventing rooms from generating on top of one another.

The generation process uses Manhattan distance to prioritize closer available placeholders, measuring distance through horizontal and vertical movement rather than diagonal distance. This helps maintain a more balanced dungeon layout by expanding outward from the existing structure.

Room types are selected using configurable probabilities that can be adjusted depending on the floor. This allows the composition of each dungeon to vary between floors. The general room configurations include:

- Straight Ways
- Two-Way Splits (Turns)
- Three-Way Splits
- Four-Way Splits

Room generation continues until a specified maximum room limit is reached. Once this limit is reached, the algorithm selects the furthest available placeholder to determine the boss room entrance. A boss room, which is three times the size of a standard room, is then placed and connected to the dungeon.

The room limit accounts for special rooms as well as normally generated rooms. These include the Spawn Room, Boss Room Entrance, Boss Room, and End Room (the exit).

<img src="assets/images/LDtkRoom1.png" alt="room example 1" width="400">
<img src="assets/images/LDtkRoom2.png" alt="room example 2" width="400">

<img src="assets/images/MapDemo.png" alt="map picture" width="400">

### Room Design with LDtk

Individual rooms are designed using LDtk, a level editor. This allows me to visually construct room layouts, position walls, and create visual elements without having to manually hardcode their positions and dimensions.

LDtk exports level data in JSON format, which the game reads and processes to construct the rooms. It also supports custom objects and additional data that can be accessed by the game, allowing room-specific information to be defined directly within the editor.

Another advantage of using LDtk is the ability to create multiple themes and variations for each room type. This increases the variety of generated dungeons without requiring entirely new room-generation logic.

<img src="assets/images/dungeonTileset.png" alt="tileset" width="600">

---

## Combat

### Enemy AI

Enemy AI was intentionally kept relatively simple to stay within the scope of the project. There are two primary enemy behaviors: ranged and melee.

Ranged enemies attempt to maintain a preferred distance from the player. If the player moves outside this range, the enemy adjusts its position to return to its preferred distance. However, ranged enemies continue attacking at their configured rate regardless of the player's distance.

Melee enemies instead move directly toward the player and attack once they are within a specified range.

Both enemy types have a configurable intelligence value that determines their ability to predict the player's movement. Higher intelligence allows enemies to lead their shots by predicting the player's future position, making their attacks more difficult to dodge.

### Enemy Spawning

Enemy properties and configuration are managed through JSON files. Each enemy has its own set of attributes, including health, movement speed, intelligence, weapon, size, minimum and maximum range, and texture information such as texture paths and animation frame counts.

This data is loaded once when the program starts and stored for reference whenever a new enemy is created. Separating enemy configuration from spawning and behavior logic makes it easier to introduce new enemy types or modify existing ones without changing the underlying systems.

Floor-specific enemy selection is also managed through JSON. Each floor defines which enemies can appear and assigns spawn weights to determine their likelihood of being selected.

When a room is added, the game checks how many enemy spawn points are available and randomly determines the number of enemies to spawn using the minimum and maximum enemy counts defined in the dungeon configuration. The spawning system then selects enemies based on their assigned weights and creates the corresponding enemies for the room.

Multiple enemies can be assigned to a single spawn point when the number of enemies exceeds the available spawn points. The system distributes enemies across the available points to keep their numbers relatively balanced. Rather than spawning all enemies simultaneously, they are introduced in waves, allowing the player to deal with groups of enemies over the course of an encounter.

### Projectile System

Projectiles use simple square-shaped hitboxes for collision detection. Although a more advanced hitbox system could be implemented in the future, this approach was sufficient for the scope and requirements of the project.

Projectile properties are controlled by the weapon that fires them. For example, each weapon defines properties such as projectile speed, size, texture, and starting position offsets. This allows different weapons to produce projectiles with different characteristics without requiring separate projectile logic for each weapon.

Once fired, a projectile continues moving until it collides with an object that supports projectile collision. These objects include players, enemies, walls, and certain environmental objects. Projectiles also have a limited lifespan to prevent them from remaining in the game indefinitely if they do not collide with anything.

Because walls are vertically projected to create the game's 2.5D appearance, their visual positions do not always correspond directly to their collision areas. To account for this, projectile collision is adjusted so that shots can pass through the lower portion of a wall and register collisions closer to its visual center. This helps make projectile impacts appear more consistent with the rendered walls.

Each projectile is also assigned a team based on who fired it. This prevents players and enemies from damaging themselves or other members of their own team.

### Damage and Knockback

The damage an enemy or player takes is determined by the projectile that hits them. This damage information originates from the weapon structure, which defines the projectile's damage value.

When an enemy is hit, the projectile is destroyed to prevent it from passing through and hitting multiple entities. Projectile penetration could potentially be added as a feature in the future.

When the player is hit, damage is applied and the player receives a brief period of I-Frames (Invincibility Frames). This prevents multiple consecutive hits in a short period, which could otherwise be game-ending, and gives the player a moment to escape danger. The player also visually blinks during this period to indicate temporary invulnerability.

The player can also dash or roll through projectiles, granting I-Frames during the first half of the dash duration. However, the player becomes vulnerable again during the second half. This prevents the dash from being abused as a completely risk-free escape mechanic. Additionally, the player is locked into the dash animation and cannot move or cancel the action until it finishes. This makes the ability rewarding when timed correctly, but potentially punishing when used carelessly.

When an enemy is hit, a knockback effect is applied. The knockback force is determined by the projectile's configuration, which originates from the weapon's JSON data. This effect briefly stuns the enemy, temporarily overriding its normal movement and attack behavior while pushing it in the direction the projectile was traveling upon impact. The stun pauses the enemy's attack timer without resetting its current AI state.

During the knockback effect, the enemy switches to a dedicated knockback animation state. This state initially flashes the enemy white to visually indicate that it has been struck, followed by a pushback animation that accompanies the knockback movement.

Rather than applying constant movement, knockback follows a decaying cubic function. Enemies initially receive the full knockback force but gradually slow down as the effect decays, simulating friction. Once the effect finishes, the enemy resumes its normal behavior.

<img src="assets/images/BossRoomDemo.gif" alt="Boss Room Demo" width="100%">

<img src="assets/images/CombatDemo.gif" alt="Combat Demo" width="100%">

---

## Weapons and Items

### Weapon Configuration

The weapon system is primarily driven by JSON configurations. Each configuration contains information such as the weapon's name, type, textures, number of frames, size, audio, ammunition, fire rates, fire modes, reload information, bullet spread, knockback force, and projectile properties such as damage and spawn positioning.

These configurations allow for a wide variety of weapons to be created through relatively simple changes to the JSON files. Separate configurations are maintained for player and enemy weapons to account for balancing differences and redundant information, such as HUD textures that are only necessary for player weapons.

Bullet spread is a configurable property that allows projectiles to deviate from their intended trajectory. For example, a bullet spread value of 5.0 allows a projectile to deviate by up to 5 degrees in either direction from its intended trajectory. This deviation originates from the weapon's barrel, as specified by its projectile information.

This configuration also affects weapons that fire multiple projectiles simultaneously, but in a different way. For example, both the player and enemy shotguns use a consistent projectile pattern rather than random deviations. Their projectiles are evenly distributed across the specified spread angle.

<img src="assets/images/DoubleBarrelHud.png" alt="shotgun picture" width="200">
<img src="assets/images/UziHud.png" alt="smg picture" width="200">
<img src="assets/images/PistolHud.png" alt="pistol picture" width="200">

### Weapon Management

Players can hold up to four weapons by default, while enemies can only hold one. Players can switch between their weapons, fire each according to its own configuration, and reload them individually. When a player attempts to pick up a weapon without having an available slot, they instead swap it with one of their currently held weapons. Weapon data is preserved during this process, meaning ammunition counts and other weapon-specific information are retained when weapons are swapped.

The weapon management system retrieves weapons from the data loaded when the program first starts. Rather than loading the JSON file every time a weapon is acquired, it performs a lookup using the weapon's name and returns the corresponding preloaded weapon data.

### Item Interactions

Currently, the only items that can appear are weapons, health items, and ammunition items.

As mentioned previously, weapons retain their individual data when swapped with ground weapons. When a weapon is picked up without swapping, the ground weapon is removed from the game.

The health items consist of half-heart and full-heart pickups. Both restore a specified amount of health but cannot restore the player beyond their maximum health. These items only appear as room-clear rewards or at the boss entrance.

The ammunition items consist of the ammo box and spread ammo box. The ammo box (green) completely refills the ammunition of the currently equipped weapon. The spread ammo box (red) instead refills 50% of the currently equipped weapon's ammunition while also restoring 20% of the ammunition for all other weapons.

Although not technically an item, the staircase is another interactable object worth mentioning. It can only be found in the End Room, which becomes accessible after defeating the floor's boss. Interacting with the staircase takes the player to the next floor, regenerating the dungeon while increasing the maximum number of generated rooms by two. Once the new dungeon is generated, rooms are assigned enemies using the updated enemy weights specified in the dungeon JSON configuration.

All interactable objects display a white glowing outline when the player is within interaction range. This provides visual feedback to indicate which objects the player can interact with.

<img src="assets/images/FullHeartItem.png" alt="full heart spritesheet" width="640">
<img src="assets/images/HalfHeartItem.png" alt="half heart spritesheet" width="640">
<img src="assets/images/AmmoBoxItem.png" alt="ammo box spritesheet" width="640">
<img src="assets/images/SpreadAmmoBoxItem.png" alt="spread ammo box spritesheet" width="640">
<img src="assets/images/Chest.png" alt="chest spritesheet" width="240">
<img src="assets/images/Staircase.png" alt="staircase spritesheet" width="120">

<img src="assets/images/ChestDemo1.png" alt="in game chest picture 1" width="350">
<img src="assets/images/ChestDemo2.png" alt="in game chest picture 2" width="350">
<img src="assets/images/ItemDemo1.png" alt="in game item picture 1" width="350">

---

## Development Challenges

One of the most challenging parts of this project was implementing dungeon generation. Initially, rooms would generate, but their connections did not always fit together logically, eventually resulting in invalid dungeon layouts. Since generation occurs at the start of the program, it was difficult to visually trace the problem. Instead, I had to step through the algorithm and examine how rooms and their connections were being generated.

Another challenge was handling unused doorways and creating proper dead ends. Even when a room with four possible doorways is generated, not all four directions will necessarily connect to another room. This could not be solved simply by placing a wall over the unused doorway, since rooms can have different shapes and layouts.

Instead, the dungeon generation system checks each room's valid connection directions and selects a compatible room layout with the unused doorways closed off. This means the final layout of a room can differ from its initially selected room type, allowing the dungeon to maintain valid connections while preventing unwanted openings.

Combat introduced a different set of challenges, particularly when implementing enemy knockback. The basic concept was straightforward: when an enemy is hit, it becomes temporarily stunned and is pushed away. However, I wanted the effect to feel more natural rather than having enemies move backward at a constant speed. To achieve this, I implemented an easing function that gradually reduces the knockback force over time, creating a more convincing sense of impact and friction.

I also wanted each weapon to have a distinct impact, so the knockback force is configurable through weapon data. This allows different weapons to produce different levels of knockback rather than applying the same force to every enemy. In addition to the movement itself, I had to incorporate a dedicated animation state for enemies while they are being knocked back. Coordinating the movement, stun behavior, and animation made this more involved than simply pushing an enemy away when hit.

Another challenge involved determining how projectile collision should behave when shots approached walls from different angles. Although collision itself was controlled through a boolean property assigned to LDtk objects, deciding how projectiles should interact with the lower half of walls required some experimentation.

I considered three different approaches: allowing projectiles to pass through the lower half of walls regardless of direction, allowing them to pass through only when fired from below the wall, or preventing them from entering the lower half from the side. Ultimately, allowing both players and enemies to shoot through the lower half of walls regardless of their firing direction provided the most balanced and consistent gameplay. This also helped avoid situations where projectile behavior felt unnecessarily restrictive depending on the angle of a shot.

---

## What I Learned

Developing Enter The Dungeon gave me valuable experience designing and building a larger application with multiple interconnected systems. One of the biggest things I learned was the importance of separating responsibilities within a program. As the project grew, systems such as enemy behavior, weapon management, projectile handling, and dungeon generation became increasingly dependent on one another. Keeping these systems organized made it easier to modify individual features without having to rewrite large portions of the code.

I also gained a better understanding of data-driven development. Using JSON to configure weapons, enemies, and dungeon generation allowed me to separate game content from the underlying implementation. This made balancing and expanding the game much easier, since many changes could be made through configuration files rather than modifying the C++ code.

Another important takeaway was learning how to approach debugging more systematically. Not every problem had an obvious cause, particularly when multiple systems interacted or when procedural generation produced inconsistent results. I became more comfortable tracing program execution, examining how data changed over time, and breaking larger problems into smaller ones that were easier to investigate.

Finally, this project gave me practical experience working with external libraries and development tools. Using Raylib, LDtk, and nlohmann/json helped me understand how different tools can be integrated into a larger software project. Overall, this experience strengthened my understanding of software design, problem-solving, and the development process involved in building a complete application.

---

## What I Could Improve / Future Work

Although the project is fully playable, there are several areas I would like to improve or expand upon in the future.

One of the main areas for improvement is the camera system. In its current implementation, the camera is bounded by the dimensions of the room. As a result, when the player approaches the edges of a room, the camera stops moving. This can also affect the cursor's position relative to the game world, potentially making aiming feel inconsistent. One solution would be to introduce a fog-of-war system that hides unexplored rooms until the player enters them through a doorway. This would allow for a more flexible camera system that follows a position between the player and the cursor, providing smoother camera movement and a more natural aiming experience.

Another area I would like to expand is room variety. Currently, there is only one variation of each room type, which can make procedurally generated dungeons feel repetitive despite their randomized layouts. Adding more room variations, layouts, and encounters would make each dungeon run feel more unique. There were also placeholder objects created for breakable and interactable environmental elements. These could include boxes, tables, or even rollable barrels, adding more interaction to the environment. I would also like to introduce shop rooms. This would first require implementing a currency system, which could then be used to purchase items and upgrades. The actual shop room could build upon the existing chest room spawning system, making it a relatively natural extension of the procedural generation system.

There are also several improvements I could make to the user interface and player health systems. For example, I could introduce additional reloading indicators, such as a mouse cursor that changes during reloading or a progress bar displayed above the player to communicate how much time remains before the weapon can be fired again. The player's health system could also be expanded to include a shield mechanic, adding another layer to combat and damage management. These additions would improve gameplay feedback while creating more opportunities to expand the game's mechanics.

I could also introduce a main menu or lobby rather than loading the player directly into a dungeon. This would provide a more complete starting experience and create an opportunity to improve the death screen. Instead of simply ending the run, the death screen could display a summary of the player's performance, such as enemies defeated, rooms explored, and time survived, before allowing them to return to the main menu.

Finally, the combat system has considerable room for improvement, particularly when it comes to enemy AI and weapon behavior. Currently, enemies primarily rely on direct attacks without accounting for obstacles within the room. By introducing environmental obstacles, the AI could be improved to navigate around objects and walls, reposition itself to establish a clear line of sight to the player, and then initiate its attack. Enemy attack behavior could also become more varied. For example, rather than continuously firing, a pistol-wielding enemy could shoot five times in quick succession before pausing for a few seconds to reload or prepare its next attack. 

The projectile system could also be expanded. Currently, projectiles are represented by simple squares, but introducing more weapon types would likely require different projectile sizes, shapes, and collision properties. This would provide an opportunity to implement a more flexible projectile hitbox system that better accommodates different weapon behaviors and projectile designs.

