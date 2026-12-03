# Enter The Dungeon
Enter The Dungeon is a top-down dungeon crawler inspired by games like Enter the Gungeon. Players fight their way through increasingly difficult dungeon floors, encountering different enemies, discovering weapons, and facing a challenging boss at the end of each floor. Each run features procedurally generated dungeon layouts, creating a different exploration and combat experience.

# Implemented Features
- Random dungeon generation
  - Dead end generation
  - Room types and grid based generation
  - Boss room selection and generation
- Wall collision detection
- Room to room camera control
- 8 direction movement with animation
- Health
- Damage
- Enemy dummy
- Simple enemy ai
- Dodge/roll animation and functionality
- Death
- Different weapon types and functionality
- UI shows current weapon, magSize, bullets left, reload on counter
- LDTK level loading
- Room enemy encounter trigger
- Map view
- Room clear rewards

# To Do Priority List (Highest to Lowest)
- Make camera positioned at some point between player and mouse
  
# Distant Features
- Black layer, change opacity over time when passed through door, 
- Make door initially closed until walked through, door is not gate, gate locks player in, door is for exploration
- Remove camera clamp after hidden layer created
- Boss health bar
- Shop room
- Reload mouse cursor
- Reload bar above head
- Add shields (temp health, always takes a full 1 hit no matter the damage)
- Item inventory
- Breakable room objects
- Usable/Interactable room objects
- Door animation
- Lobby/main menu
- Better projectile hitbox (for guns that dont shoot circular projectiles)
- Enemy attack patterns
- Enemy line of sight
- Advanced enemy AI (path finding)
- Free placed rooms instead of grid
- Different sized rooms

# Notes to Self
- Build special spawn chance and caps into dungeon.json
- Make usable json
