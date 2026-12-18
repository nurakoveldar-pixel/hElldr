3D Horror Game — Semester 1 Prototype Review
1. Game Concept
This is a 3D first-person horror game prototype made in Godot 4, with 3D models created in Blender. The player explores a two-storey house and can interact with doors. The project is being developed into an atmospheric horror game focused on exploration and interaction.
2. Current Progress
- [x] Two-storey 3D house environment
- [x] First-person player movement
- [x] WASD movement controls
- [x] Jumping using Space
- [x] Interior lighting
- [x] Furniture: beds, chairs, wardrobes, lamps, shelves, sofas, tables and carpets
- [x] Painting frames and interior decorations
- [x] Doors that can open and close
- [x] Player RayCast3D for detecting doors
- [x] Pressing E to open and close doors
- [x] Door animations using AnimationPlayer
- [ ] Switching lights on and off (in progress)
- [ ] Ambient sounds and sound effects
- [ ] Additional horror events and gameplay mechanics
- [ ] Main objectives and ending
3. Prototype Screenshots
Screenshot 1: Door in the House

A close-up view of a wooden door in the house environment.
Screenshot 2: Furnished Living Room

A view of the furnished living room, showing chairs, tables, a sofa, carpet, windows and interior decorations.
4. How One Feature Works: Door Interaction System
Scene: door.tscn
Detection component: RayCast3D on the player
Animation component: AnimationPlayer in the door setup

When the player aims the RayCast3D at a door and presses E, the interaction system detects the door and triggers its opening or closing animation through AnimationPlayer. The player sees the door move between its open and closed positions.

Predicted effect of a change: If the interaction key were changed from E to F in the input-handling code, the player would need to press F to open or close doors instead.
5. Semester 2 Roadmap
Feature	Description	Priority
Light Interaction System	Finish the system that lets the player switch lights on and off.	High
Sound Design	Add ambient sounds, footsteps and door sound effects.	High
Horror Mechanics	Add suspenseful events, unexpected sounds and environmental changes.	High
Object Interaction	Add interactions with more objects around the house.	Medium
Game Objectives	Create tasks that give the player a purpose for exploring the house.	Medium
