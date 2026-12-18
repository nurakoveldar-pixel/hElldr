# My 3D Horror Game – Semester 1 Prototype Review

## 1. Game Concept

My project is a 3D first-person horror game developed using Godot 4, with 3D models created in Blender. The player explores a two-storey house, interacts with objects such as doors, and experiences an atmospheric horror environment. The goal is to develop an immersive horror game with exploration and interactive gameplay.

## 2. Current Progress

- [x] Two-storey 3D house environment
- [x] First-person player movement
- [x] WASD movement controls
- [x] Jumping using Space
- [x] Interior lighting
- [x] Beds, chairs, wardrobes, lamps, shelves, sofas, tables and carpets
- [x] Painting frames and interior decorations
- [x] Functional doors
- [x] RayCast3D player detection system
- [x] Opening and closing doors using the E key
- [x] Door animations using AnimationPlayer
- [ ] Switching lights on and off (in progress)
- [ ] Ambient sounds and sound effects
- [ ] Additional horror mechanics
- [ ] Main objectives and ending

## 3. Prototype Screenshots

### Screenshot 1: Living Room

![Living Room](screenshots/living-room.png)

*The furnished living room showing the interior design, furniture and decorations.*

### Screenshot 2: Door Interaction

![Door Interaction](screenshots/door-interaction.png)

*The player interacting with a door using the RayCast3D detection system and E key.*

## 4. How One Feature Works: Door Interaction System

**Scene:** `door.tscn`

**Detection Component:** `RayCast3D`

**Animation Component:** `AnimationPlayer`

The door interaction system allows the player to open and close doors.

When the player looks towards a door and presses the E key, the player's RayCast3D detects the door. The interaction system triggers the appropriate animation through AnimationPlayer, allowing the door to open or close.

The player can see the door move through its opening and closing animations.

**Predicted change:**

If the interaction key were changed from E to F, the player would need to press F instead of E to interact with doors.

## 5. Semester 2 Roadmap

| Feature | Description | Priority |
|---|---|---|
| Light Interaction System | Complete the system that allows players to switch lights on and off. | High |
| Sound Design | Add ambient sounds, footsteps and door sound effects. | High |
| Horror Mechanics | Introduce horror events, unexpected sounds and environmental changes. | High |
| Object Interaction | Allow players to interact with additional objects around the house. | Medium |
| Game Objectives | Create objectives and tasks that give players a purpose to explore the house. | Medium |
