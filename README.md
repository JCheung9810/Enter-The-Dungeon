# Enter The Dungeon
Enter The Dungeon is a top-down dungeon crawler inspired by games like Enter the Gungeon. Players fight their way through increasingly difficult dungeon floors, encountering different enemies, discovering weapons, and facing a challenging boss at the end of each floor. Each run features procedurally generated dungeon layouts, creating a different exploration and combat experience.

# Build & Run Instructions

## Requirements

**To play the game:**
- Windows 64-bit
- No additional software or dependencies required when using the included executable.

**To build from source:**
- MinGW-w64 (w64devkit)
- Raylib
- GNU Make
- Visual Studio Code (recommended for development and debugging)

## Running the Game

To play the precompiled version, navigate to the project root directory and run `game.exe`. Ensure the `assets` directory is present alongside the executable, as the game relies on external resources.

## Building from Source

1. Install and configure MinGW-w64 (w64devkit), Raylib, and GNU Make.
2. Ensure the compiler and Raylib paths in the Makefile match your installation.
3. Open the project directory in Visual Studio Code.
4. Open the integrated terminal and run:

   ```bash
   make
   ```

5. Once compilation finishes, `game.exe` will be generated in the project root directory.

## Debugging

The project includes preconfigured VS Code settings for IntelliSense, building, and debugging.

To build and launch the game with the debugger, open the project in Visual Studio Code and press `F5`. This automatically runs the Makefile through the configured build task before launching the game using GDB.

# Controls
- W/A/S/D: Walk
- Left Click: Shoot
- R: Reload
- E/Q: Switch Weapons
- F: Interact
- Space: Roll/Dodge

## Dev Controls
- 4: Toggle Room Information
- 5: Toggle Player Movement Hitbox Vision
- 6: Toggle Player/Enemy Hurtbox Vision
- 7: Toggle Speed Boost
- 8: Toggle Camera Lock (Scroll Wheel to Zoom)
- 9: Toggle Wall Collision
- 0: Regenerate Dungeon

# Implemented Features

## Procedural Generation
- Randomized, grid-based dungeon generation
- Multiple room types and dead-end generation
- Boss room selection and placement
- Room connectivity and layout generation

## Player Systems
- Eight-directional movement with animations
- Health and damage systems
- Dodge/roll mechanic
- Player death handling
- Room-to-room camera transitions

## Combat
- Multiple weapon types
- Weapon-specific functionality
- Ammunition and magazine tracking
- Reloading system
- Projectile and wall collision detection

## Enemy Systems
- Enemy spawning and encounter triggers
- Basic enemy AI
- Enemy damage and health
- Room-clear detection

## Other Systems
- LDtk level loading
- Minimap and dungeon navigation
- Room-clear rewards
- Weapon and ammunition UI
